# Build Tools

Over the last few lessons, we've expanded the quantity and complexity of the Starlark we're writing.
As we continue, we'll want to follow the conventions and practices you'll see in other Bazel repositories.
Additionally, we'll need more powerful tools as our repository grows in scope and scale.
Bazel's maintainers publish tools to solve these problems too.
Today, we'll cover two tools that make Bazel maintenance easier: `buildifier` and `buildozer`.

## Installation

`buildifier` and `buildozer` are both defined in the [`buildtools`](https://github.com/bazelbuild/buildtools) repository.
`buildifier` is both the standard formatter for BUILD and .bzl files as well as a linter.
`buildozer` is a command line tool that lets us update BUILD files programatically.
Both tools are available on several package managers, and can also be built from source.
The official installation instructions are available on GitHub:

- [buildifier README](https://github.com/bazelbuild/buildtools/blob/main/buildifier/README.md)
- [buildozer README](https://github.com/bazelbuild/buildtools/blob/main/buildozer/README.md)

Once you have everything installed, you can verify the installation by running:

```sh
$ buildifier --version
buildifier version: 8.2.1
buildifier scm revision: b1e23f1025b8556cc75eebb28ff7f40b8930d353

$ buildozer --version
buildozer version: 8.2.1
buildozer scm revision: b1e23f1025b8556cc75eebb28ff7f40b8930d353
```

Once you see output similar to the above, you're ready for the next step.

## Formatting and Linting

If you remember from [Lesson 2](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-2:-Creating-Packages) and [Lesson 7,](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-7:-Authoring-Rules) Starlark is a dialect of Python.
In general, Bazel recommends following the [PEP 8 Style Guide](https://peps.python.org/pep-0008/) with a few notable exceptions:

- Bazel strictly enforces that variables prefixed with `_` are private
- There are no strict line length limits.
  The 79 character per line limit from PEP 8 is recommended when possible; however, automated changes may frequently exceed that limit.
- PEP 8 guidance on Python Language features not present in Starlark may be ignored.
  For example, the `is` operator does not exist in Starlark, so it cannot be used for the comparison of singletons.

`buildifier` is the primary tool we'll use to detect and fix violations of these rules.
In most production repositories, `buildifier` should be installed as a pre-commit hook or executed as a validation step prior to merging new code.
In this repository, we'll manually execute the tool from the CLI to understand and discuss the feedback it provides.

To lint the entire repository, we'll use `buildifier` in recursive mode and have it warn us about any rule violations it encounters:

```sh
$ buildifier --lint=warn -r ./
rules/noop.bzl:5: unused-variable: Variable "ctx" is unused. Please remove it. (https://github.com/bazelbuild/buildtools/blob/main/WARNINGS.md#unused-variable)
rules/print.bzl:6: print: "print()" is a debug function and shouldn't be submitted. (https://github.com/bazelbuild/buildtools/blob/main/WARNINGS.md#print)
rules/print.bzl:9: print: "print()" is a debug function and shouldn't be submitted. (https://github.com/bazelbuild/buildtools/blob/main/WARNINGS.md#print)
rules/print.bzl:11: print: "print()" is a debug function and shouldn't be submitted. (https://github.com/bazelbuild/buildtools/blob/main/WARNINGS.md#print)
```

The first thing you'll notice after completion is the automatic correction of formatting across files.
Like Go, buildifier prescribes a correct formatting which should be followed.
As we inspect files, we'll see the following rules have been applied:

- All structured data should have comma delimiters between entries and after the final entry
- Lists should be sorted alphabetically
- Lists should render one entry per line
- Load statements should be sorted alphabetically

Additionally, we'll see that we've broken a few style rules in the code we've written.
In particular,

- [unused-variable: Variable "ctx" is unused. Please remove it.](https://github.com/bazelbuild/buildtools/blob/main/WARNINGS.md#unused-variable)
- [print: "print()" is a debug function and shouldn't be submitted.](https://github.com/bazelbuild/buildtools/blob/main/WARNINGS.md#print)

Let's fix these.
The first issue was reported in `rules/noop.bzl` on line 5.
The file currently looks like:

```python
"""
A build rule which does nothing.
"""

def _noop_binary_impl(ctx):
    pass

noop_binary = rule(
    implementation = _noop_binary_impl,
)
```

As is the case in Python, we can better indicate that the variable `ctx` is unused by giving it the anonymous name `_`.
Which produces the file:

```python
"""
A build rule which does nothing.
"""

def _noop_binary_impl(_):
    pass

noop_binary = rule(
    implementation = _noop_binary_impl,
)
```

If we re-run `buildifier`, we'll see the warning has been resolved:

```sh
$ buildifier --lint=warn -r ./
rules/print.bzl:6: print: "print()" is a debug function and shouldn't be submitted. (https://github.com/bazelbuild/buildtools/blob/main/WARNINGS.md#print)
rules/print.bzl:9: print: "print()" is a debug function and shouldn't be submitted. (https://github.com/bazelbuild/buildtools/blob/main/WARNINGS.md#print)
rules/print.bzl:11: print: "print()" is a debug function and shouldn't be submitted. (https://github.com/bazelbuild/buildtools/blob/main/WARNINGS.md#print)
```

Since we modified the rule, we should validate that is still functions correctly:

```sh
$ bazelisk build //rules:noop
INFO: Analyzed target //rules:noop (5 packages loaded, 7 targets configured).
INFO: Found 1 target...
Target //rules:noop up-to-date (nothing to build)
INFO: Elapsed time: 7.515s, Critical Path: 0.01s
INFO: 1 process: 1 internal.
INFO: Build completed successfully, 1 total action
```

The remaining violations come from `rules/print.bzl`
That file currently looks like:

```python
"""
A build rule which prints the evaluation context.
"""

def _print_binary_impl(ctx):
    print("Processing target {}".format(ctx.label))

    for _index, tag in enumerate(ctx.attr.tags):
        print("  tag = \'{}\'".format(tag))

    print(dir(ctx))

print_binary = rule(
    implementation = _print_binary_impl,
)
```

Normally, the `print` calls we've strewn about would be distracting to users.
In production rules, they should be removed entirely, or commented out until future rule authors need to consult their values intentionally.
In this repository, we're consulting the values for education purposes, so we'll suppress the warnings.
`buildifier` can inspect comment strings, and checks for a special form which can be used to ignore single instances of a warning.
It is helpful in select circumstances; however, adhering to the style guide creates the most consistent developer experience.
Disable linter warnings only when necessary.

In this case, we'll use `# buildifier: disable=print` to retract these warnings:

```python
"""
A build rule which prints the evaluation context.
"""

def _print_binary_impl(ctx):
    # buildifier: disable=print
    print("Processing target {}".format(ctx.label))

    for _index, tag in enumerate(ctx.attr.tags):
    for _, tag in enumerate(ctx.attr.tags):
        # buildifier: disable=print
        print("  tag = \'{}\'".format(tag))

    # buildifier: disable=print
    print(dir(ctx))

print_binary = rule(
    implementation = _print_binary_impl,
)
```

Now we should finally see no results returned from `buildifier`:

```sh
buildifier --lint=warn -r ./
```

As we did before, we'll also validate that the rules still functions correctly:

```sh
$ bazelisk build //rules:print
DEBUG: ~/bite-sized-bazel/rules/print.bzl:7:10: Processing target @@//rules:print
DEBUG: ~/bite-sized-bazel/rules/print.bzl:11:14:   tag = 'tag1'
DEBUG: ~/bite-sized-bazel/rules/print.bzl:11:14:   tag = 'tag2'
DEBUG: ~/bite-sized-bazel/rules/print.bzl:11:14:   tag = 'tag3'
DEBUG: ~/bite-sized-bazel/rules/print.bzl:14:10: ["actions", "aspect_ids", "attr", "bin_dir", "build_file_path", "build_setting_value", "check_placeholders", "configuration", "coverage_instrumented", "created_actions", "disabled_features", "exec_groups", "executable", "expand_location", "expand_make_variables", "features", "file", "files", "fragments", "genfiles_dir", "info_file", "label", "outputs", "resolve_command", "resolve_tools", "rule", "runfiles", "split_attr", "super", "target_platform_has_constraint", "tokenize", "toolchains", "var", "version_file", "workspace_name"]
INFO: Analyzed target //rules:print (1 packages loaded, 1 target configured).
INFO: Found 1 target...
Target //rules:print up-to-date (nothing to build)
INFO: Elapsed time: 0.095s, Critical Path: 0.00s
INFO: 1 process: 1 internal.
INFO: Build completed successfully, 1 total action
```

## Command Line BUILD File Access

At this point, we've manually edited each of the BUILD files we've needed.
However, some classes of work will require making repetitive updates across many BUILD files.
We've also been using the `query` command to inspect the state of the repository.
`query` is a great tool for evaluating the relationships between targets; however, it's sometimes easier to formulate our questions in terms of rules.
`buildozer` helps solve both of these problems.

### Print

The first `buildozer` command we'll learn about is `print`.
We can use `print` to perform static analysis of BUILD files, without needing to evaluate the rules they contain.
This allows us to ask questions which may not be answered through the target graph.

For example, we can see what kind of rule defines the `//rules:print` target we just edited.

```sh
$ buildozer 'print kind' //rules:print
print_binary
```

Which matches the target's definition in `rules/BUILD`:

```python
print_binary(
    name = "print",
    tags = [
        "tag1",
        "tag2",
        "tag3",
    ],
)
```

Instead of opening a file to view that rule, we can also ask `buildifier` to print it for us:

```sh
$ buildozer 'print rule' //rules:print
print_binary(
    name = "print",
    tags = [
        "tag1",
        "tag2",
        "tag3",
    ],
)
```

We can also print the name of every rule in the `rules` package which was defined with the `product` rule we wrote in Lesson 7.

```sh
$ buildozer 'print name' //rules:%product
two
three
six
twenty_four
```

We can print almost any attribute of a rule, for example `deps`:

```sh
$ buildozer 'print deps' //greeter:java_json
[//libraries/stdlib/java:strings @maven//:com_google_code_gson_gson]
```

With a few other command line tools, like `sed`, `awk`, and `cut`, we can very quickly process information about our BUILD files.
If we need to update BUILD files with that information, we can also use `buildozer`.

### Modifying BUILDs

In Lesson 7, we went through several cycles of defining targets with the `product` rule.
Let's extend that package further by creating a target to represent the number five.
Instead of manually editing the `rules/BUILD` file, we'll use `buildozer`.

First, we'll create the target:

```sh
$ buildozer 'new product five' //rules:__pkg__
fixed ~/bite-sized-bazel/rules/BUILD
```

Because five is prime, we can't define it as a product of our other targets.
We need to set the `number` attribute with `buildozer`

```sh
$ buildozer 'set number 5' //rules:five
fixed ~/bite-sized-bazel/rules/BUILD
```

Now if we look at the rules/BUILD` file, we'll see the following addition:

```python
product(
    name = "five",
    number = 5,
)
```

`buildozer` will always produce results that conform to what `buildifier` expects, which saves us manual clean up.
Much like the `print` command, we can update any attribute.
Let's set some dependencies with `buildozer` by creating a target for one hundred twenty.

```sh
$ buildozer 'new product one_hundred_twenty' //rules:__pkg__
fixed ~/bite-sized-bazel/rules/BUILD

$ buildozer 'add deps //rules:twenty_four //rules:five' //rules:one_hundred_twenty
fixed ~/bite-sized-bazel/rules/BUILD
```

Let's try building that target, and inspecting the file it produces:

```sh
$ bazelisk build //rules:one_hundred_twenty
INFO: Analyzed target //rules:one_hundred_twenty (5 packages loaded, 13 targets configured).
INFO: Found 1 target...
Target //rules:one_hundred_twenty up-to-date:
  bazel-bin/rules/one_hundred_twenty.product
INFO: Elapsed time: 6.931s, Critical Path: 0.02s
INFO: 2 processes: 2 internal.
INFO: Build completed successfully, 2 total actions

$ cat bazel-bin/rules/one_hundred_twenty.product
120
```

We can also use `buildozer` to update multiple targets at once.
Since we're discussing products, let's create a target for the multiplicative identity one.
We'll then add that target to the dependency lists of each of the targets defined with `product`:

```sh
$ buildozer 'print name' //rules:%product
two
three
six
twenty_four
five
one_hundred_twenty

$ buildozer 'new product one' //rules:__pkg__
fixed ~/bite-sized-bazel/rules/BUILD

$ buildozer 'set number 1' //rules:one
fixed ~/bite-sized-bazel/rules/BUILD

$ buildozer 'add deps //rules:one' //rules:two //rules:three //rules:six //rules:twenty_four //rules:five //rules:one_hundred_twenty
fixed ~/bite-sized-bazel/rules/BUILD

$ bazelisk build //rules:one_hundred_twenty
INFO: Analyzed target //rules:one_hundred_twenty (5 packages loaded, 13 targets configured).
INFO: Found 1 target...
Target //rules:one_hundred_twenty up-to-date:
  bazel-bin/rules/one_hundred_twenty.product
INFO: Elapsed time: 6.931s, Critical Path: 0.02s
INFO: 2 processes: 2 internal.
INFO: Build completed successfully, 2 total actions

$ cat bazel-bin/rules/one_hundred_twenty.product
120
```

## State of the Repo

We haven't changed much of the graph, but we should continue to develop good habits on inspecting the dependency graph:

```sh
bazelisk query "//..." --output=graph --nograph:factored > visualizations/src/build_tools_graph_unfactored.gv
dot -Tpng < visualizations/src/build_tools_graph_unfactored.gv > visualizations/out/build_tools_graph_unfactored.png
```

Which generates:

[![The overall graph of our repository- showing the new product nodes and their dependencies](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/build_tools_graph_unfactored.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/build_tools_graph_unfactored.png)

The most notable change is the dependency tree stemming out of `rules:one` and leading up to `rules:one_hundred_twenty`.

To compare your progress, you can view [these changes on GitHub](https://github.com/nnichols/bite-sized-bazel/tree/v8).

[Previous - Lesson 7: Authoring Rules](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-7:-Authoring-Rules)
|
[Next - Lesson 9: Symbolic Macros](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-9:-Symbolic-Macros)

## Further Reading

- [buildifier README](https://github.com/bazelbuild/buildtools/blob/main/buildifier/README.md)
- [buildozer README](https://github.com/bazelbuild/buildtools/blob/main/buildozer/README.md)
- [bzl Style Guide](https://bazel.build/rules/bzl-style)
- [PEP 8 Style Guide](https://peps.python.org/pep-0008/)
- [Buildifier Warnings](https://github.com/bazelbuild/buildtools/blob/main/WARNINGS.md)
