# Authoring Rules

Now that we've seen Bazel's built-in rules, and the rules provided by our external dependencies, let's write our own custom rules in Starlark.
Custom rules are the primary tool we have to extend Bazel to support new languages, frameworks, and build patterns.
In this lesson, we'll create rules that define rule targets we can build with Bazel.
In the future, we'll learn how to write rules that can be executed and tested.

Let's give our rules a directory of their own.

```sh
mkdir rules
```

## Minimal Example

To understand how rules are defined and used, we'll build a rule that does nothing.
Like the tags we defined in [Lesson 6,](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-6:-General-Rules) rules are defined in Starlark files with the `.bzl` extension.
[Starlark](https://bazel.build/rules/language) is a dialect of Python used to define Bazel BUILD files and extensions.
Let's create a file for our new rule:

```sh
touch rules/noop.bzl
```

Rules are defined with the `rule` function.
For now, we'll call this function with a single attribute `implementation` which points to the function that implements the rule.
This function must accept a single argument, `ctx`, which is the rule context, and we'll learn more about it later.
For now, let's use the `pass` statement to make our implementation function do nothing.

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

Now that we've defined our rule, we can use it in a BUILD file.
Let's turn the `rules` directory into a package so we can try it out.

```sh
touch rules/BUILD
```

Now we'll use the `load` function to import our rule into the BUILD file, and then define a target with it.

```python
"""
Example usage of our custom rules.
"""

load(":noop.bzl", "noop_binary")

noop_binary(name = "noop")
```

We can now build our new target with Bazel.

```sh
$ bazelisk build //rules:noop
Starting local Bazel server (8.3.1) and connecting to it...
INFO: Analyzed target //rules:noop (5 packages loaded, 7 targets configured).
INFO: Found 1 target...
Target //rules:noop up-to-date (nothing to build)
INFO: Elapsed time: 6.809s, Critical Path: 0.01s
INFO: 1 process: 1 internal.
INFO: Build completed successfully, 1 total action
```

As expected, the build succeeds, but nothing happens.
Like the `filegroup` rule we used in [Lesson 3,](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-3:-Building-Artifacts) we're able to define a target that Bazel knows about which doesn't produce any output artifacts.
Before we try to produce any output, let's learn a bit more about the rule context.

## Rule Context

While debugging, functions like `print` can be useful to see the values of variables in their context.
The rule context, `ctx`, provides a lot of useful information about the rule target being built.
Going forward, we'll need to refer to the values stored in the context, so let's try printing some of them out.
To keep our rules organized, let's create a new file to define a new rule which prints out some context information.

```sh
touch rules/print.bzl
```

Now define a `print_binary` rule that prints out some information about its context.

```python
"""
A build rule which prints the evaluation context.
"""

def _print_binary_impl(ctx):
    print(dir(ctx))

print_binary = rule(
    implementation = _print_binary_impl,
)
```

The `dir` function will list all of the keys in the `ctx` object.
Now we can use this new rule in our BUILD file to see what information is available.
Let's add a new target to our `rules/BUILD` file.

```python
"""
Example usage of our custom rules.
"""

load(":noop.bzl", "noop_binary")
load(":print.bzl", "print_binary")

noop_binary(name = "noop")

print_binary(
    name = "print",
)
```

Let's build our new target to see what our print rule outputs.

```sh
$ bazelisk build //rules:print
Starting local Bazel server (8.3.1) and connecting to it...
DEBUG: ~/bite-sized-bazel/rules/print.bzl:11:10: ["actions", "aspect_ids", "attr", "bin_dir", "build_file_path", "build_setting_value", "check_placeholders", "configuration", "coverage_instrumented", "created_actions", "disabled_features", "exec_groups", "executable", "expand_location", "expand_make_variables", "features", "file", "files", "fragments", "genfiles_dir", "info_file", "label", "outputs", "resolve_command", "resolve_tools", "rule", "runfiles", "split_attr", "super", "target_platform_has_constraint", "tokenize", "toolchains", "var", "version_file", "workspace_name"]
INFO: Analyzed target //rules:print (5 packages loaded, 7 targets configured).
INFO: Found 1 target...
Target //rules:print up-to-date (nothing to build)
INFO: Elapsed time: 6.904s, Critical Path: 0.01s
INFO: 1 process: 1 internal.
INFO: Build completed successfully, 1 total action
```

Several of these keys should be familiar from previous lessons:

- `label` is the fully qualified name of the target being built.
- `attr` is a dictionary of the attributes passed to the rule when the target was defined.
  For example, tags.
- `workspace_name` is the name of the workspace containing the target.

Let's modify our rule implementation to print out some of these values:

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

We'll also update our BUILD file to pass in some tags to see them printed out.

```python
"""
Example usage of our custom rules.
"""

load(":noop.bzl", "noop_binary")
load(":print.bzl", "print_binary")

noop_binary(name = "noop")

print_binary(
    name = "print",
    tags = ["tag1", "tag2", "tag3"],
)
```

Now when we build our target, we should see the label and tags printed out:

```sh
$ bazelisk build //rules:print
DEBUG: ~/bite-sized-bazel/rules/print.bzl:6:10: Processing target @@//rules:print
DEBUG: ~/bite-sized-bazel/rules/print.bzl:9:14:   tag = 'tag1'
DEBUG: ~/bite-sized-bazel/rules/print.bzl:9:14:   tag = 'tag2'
DEBUG: ~/bite-sized-bazel/rules/print.bzl:9:14:   tag = 'tag3'
DEBUG: ~/bite-sized-bazel/rules/print.bzl:11:10: ["actions", "aspect_ids", "attr", "bin_dir", "build_file_path", "build_setting_value", "check_placeholders", "configuration", "coverage_instrumented", "created_actions", "disabled_features", "exec_groups", "executable", "expand_location", "expand_make_variables", "features", "file", "files", "fragments", "genfiles_dir", "info_file", "label", "outputs", "resolve_command", "resolve_tools", "rule", "runfiles", "split_attr", "super", "target_platform_has_constraint", "tokenize", "toolchains", "var", "version_file", "workspace_name"]
INFO: Analyzed target //rules:print (5 packages loaded, 7 targets configured).
INFO: Found 1 target...
Target //rules:print up-to-date (nothing to build)
INFO: Elapsed time: 6.904s, Critical Path: 0.01s
INFO: 1 process: 1 internal.
INFO: Build completed successfully, 1 total action
```

Going forward, we'll use the rule context to access information about the target being built, and to create output artifacts.
As we write more complex rules, you may want to insert your own `print` statements to see what values are available in the context.
While this can be useful for debugging, remember that your logs are visible to anyone who builds your target.
In production use cases, you will want to remove your `print` statements for end users.

Now that we know how to inspect the rule context, let's produce some output.

## Producing Output

In the previous output, we saw that the rule context has an `actions` attribute.
[Actions](https://bazel.build/rules/lib/builtins/actions) are how the rule implementation tells Bazel to produce output artifacts.
Actions are created by calling methods on the `ctx.actions` object.

Let's create a new rule that produces a simple text file as output.
We'll begin by creating a new Starlark file for our rule.

```sh
touch rules/hello.bzl
```

We'll now create a `hello` rule that produces a text file containing a greeting.
Note: This rule did not suffix its name with `_binary`.
Bazel and Starlark, like many programming languages, use naming conventions to indicate the purpose of a function or variable.
Many rules will use suffixes like `_binary`, `_library`, or `_test` to indicate the type of target they define; however, this is not required.
In your production rules, please refer to [Bazel's official guidance.](https://bazel.build/rules/bzl-style)

Now we can define our `hello` rule.

```python
"""
A build rule which generates a file with a static greeting
"""

def _hello_impl(ctx):
    out = ctx.actions.declare_file(ctx.label.name)
    ctx.actions.write(
        output = out,
        content = "Hello\n",
    )

    return [DefaultInfo(files = depset([out]))]

hello = rule(
    implementation = _hello_impl,
)
```

The above code introduces three new concepts:

- `ctx.actions.declare_file` declares that the rule will create a file with the given name.
  By default, the filename is relative to the package directory.
  In the above example, we're naming the output file with the same name as the label of the target being built.
- `ctx.actions.write` creates an action that writes the given content to the specified output file.
- [`depset`](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#depset) is a data structure unique to Bazel and Starlark.
  It is similar to a set, but is aware of transitive dependency relationships.
  Here, we're using it to return the output file we created as part of the target's default information.
  This allows other targets to depend on the output file and any dependencies it may declare.
  In this case, the only item we're including in the `depset` is the output file itself.
  We don't have any dependencies ourselves, but if we did, we would include them here.

Now we'll update `rules/BUILD` to use our new rule.

```python
"""
Example usage of our custom rules.
"""

load(":noop.bzl", "noop_binary")
load(":print.bzl", "print_binary")
load(":hello.bzl", "hello")

noop_binary(name = "noop")

print_binary(
    name = "print",
    tags = ["tag1", "tag2", "tag3"],
)

hello(
    name = "hello_world"
)
```

Now we can build our new target to see the output file it produces.

```sh
$ bazelisk build //rules:hello_world
INFO: Analyzed target //rules:hello_world (5 packages loaded, 7 targets configured).
INFO: Found 1 target...
Target //rules:hello_world up-to-date:
  bazel-bin/rules/hello_world
INFO: Elapsed time: 7.155s, Critical Path: 0.01s
INFO: 1 process: 1 action cache hit, 1 internal.
INFO: Build completed successfully, 1 total action

$ cat bazel-bin/rules/hello_world
Hello
```

Congratulations!
You've written your first custom Bazel rule that produces an output artifact.

### Rule Experimentation

As we've hinted at several times, Bazel treats our custom rule targets just like any other target.
We can depend on them, build them, and use them in other rules.
For example, we can invoke our rule multiple times to create multiple greeting files.

```python
"""
Example usage of our custom rules.
"""

load(":noop.bzl", "noop_binary")
load(":print.bzl", "print_binary")
load(":hello.bzl", "hello")

noop_binary(name = "noop")

print_binary(
    name = "print",
    tags = ["tag1", "tag2", "tag3"],
)

hello(
    name = "hello_world"
)

hello(
    name = "hello_world_again"
)
```

Which creates another greeting file when we build it.

```sh
$ bazelisk build //rules:hello_world_again
INFO: Analyzed target //rules:hello_world_again (5 packages loaded, 7 targets configured).
INFO: Found 1 target...
Target //rules:hello_world_again up-to-date:
  bazel-bin/rules/hello_world_again
INFO: Elapsed time: 7.287s, Critical Path: 0.02s
INFO: 2 processes: 2 internal.
INFO: Build completed successfully, 2 total actions

$ cat bazel-bin/rules/hello_world_again
Hello
```

We can also depend on our rule targets from other rules, just like any other target.
Let's try it out by creating an alias for one of our greeting files.

```python
"""
Example usage of our custom rules.
"""

load(":noop.bzl", "noop_binary")
load(":print.bzl", "print_binary")
load(":hello.bzl", "hello")

noop_binary(name = "noop")

print_binary(
    name = "print",
    tags = ["tag1", "tag2", "tag3"],
)

hello(
    name = "hello_world"
)

hello(
    name = "hello_world_again"
)

alias(
    name = "hello_again",
    actual = ":hello_world_again"
)
```

Which is also buildable:

```sh
$ bazelisk build //rules:hello_again
INFO: Analyzed target //rules:hello_again (4 packages loaded, 8 targets configured).
INFO: Found 1 target...
Target //rules:hello_world_again up-to-date:
  bazel-bin/rules/hello_world_again
INFO: Elapsed time: 0.285s, Critical Path: 0.01s
INFO: 1 process: 1 action cache hit, 1 internal.
INFO: Build completed successfully, 1 total action
```

### Verifying Your Progress

Thinking about the `hello` rule we just wrote, what would happen if we had forgotten to return the `DefaultInfo` object?
In the spirit of experimentation, let's find out!

```sh
touch rules/hello_temp.bzl
```

We'll copy the contents of `rules/hello.bzl` into our new file, and then modify it to remove the return statement.

```python
"""
A build rule which generates a temp file with a static greeting
"""

def _hello_temp_impl(ctx):
    out = ctx.actions.declare_file(ctx.label.name)
    ctx.actions.write(
        output = out,
        content = "Hello\n",
    )


hello_temp = rule(
    implementation = _hello_temp_impl,
)
```

Now we'll try to use our new rule in the BUILD file.

```python
"""
Example usage of our custom rules.
"""

load(":noop.bzl", "noop_binary")
load(":print.bzl", "print_binary")
load(":hello.bzl", "hello")
load(":hello_temp.bzl", "hello_temp")

noop_binary(name = "noop")

print_binary(
    name = "print",
    tags = ["tag1", "tag2", "tag3"],
)

hello(
    name = "hello_world"
)

hello(
    name = "hello_world_again"
)

alias(
    name = "hello_again",
    actual = ":hello_world_again"
)

hello_temp(
    name = "hello_world_temp"
)
```

Now let's try to build our new target.

```sh
$ bazelisk build //rules:hello_world_temp
NFO: Analyzed target //rules:hello_world_temp (5 packages loaded, 7 targets configured).
INFO: Found 1 target...
Target //rules:hello_world_temp up-to-date (nothing to build)
INFO: Elapsed time: 6.962s, Critical Path: 0.02s
INFO: 1 process: 1 internal.
INFO: Build completed successfully, 1 total action
```

We can see that the build succeeded, but no output file was created.
As we work with more complex rules, it's important to remember to return the appropriate information about the outputs your rule creates.
Additionally, small, incremental checks like this can help you verify that your rule is working as expected.
It's often easier to compose multiple simple rules and targets than to write a single complex rule.

Now that we can write a simple greeting, let's mirror the functionality in the `greeter` package we created in [Lesson 3.](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-3:-Building-Artifacts)

## Rule Attributes

The first greeters we wrote took a user's name as a command line argument to produce a personalized greeting.
We've seen the `format` function, which we can use to format strings in Starlark.
Now let's see how we can pass a name into a rule.

We'll begin by creating a new Starlark file for our rule.

```sh
touch rules/greeter.bzl
```

Now we can define our `greeter` rule.

```python
"""
A build rule which generates a file with a greeting to a specified user.
"""

def _greeter_impl(ctx):
    out = ctx.actions.declare_file(ctx.label.name)
    ctx.actions.write(
        output = out,
        content = "Hello, {}\n".format(ctx.attr.username),
    )

    return [DefaultInfo(files = depset([out]))]

greeter = rule(
    implementation = _greeter_impl,
    attrs = {
        "username": attr.string(),
    },
)
```

The `attrs` parameter to the `rule` function defines the attributes that can be passed to the rule when a target is defined.
Here, we've defined a single attribute, `username`, which is a string.
The value of this attribute is accessible in the rule implementation via `ctx.attr.username`.
Now let's update `greeter/BUILD` to use our new rule:

```python
"""
Greet people in multiple languages!
"""

load("@rules_java//java:defs.bzl", "java_binary")
load("@rules_python//python:py_binary.bzl", "py_binary")
load("//:tags.bzl", "java_tag", "python_tag")
load("//rules:greeter.bzl", "greeter")

py_binary(
    name = "python",
    srcs = [
        "hello.py",
    ],
    deps = [
        "//libraries/stdlib/python:strings",
    ],
    main = "hello.py",
    tags = [python_tag],
)

py_binary(
    name = "python_json",
    srcs = [
        "hellojson.py",
    ],
    deps = [
        "//libraries/stdlib/python:strings",
        "@pypi//json_lineage:pkg"
    ],
    main = "hellojson.py",
    tags = [python_tag],
)

java_binary(
    name = "java",
    srcs = [
        "Hello.java",
    ],
    deps = [
        "//libraries/stdlib/java:strings",
    ],
    main_class = "Hello",
    tags = [java_tag],
)

java_binary(
    name = "java_json",
    srcs = [
        "HelloJson.java",
    ],
    deps = [
        "//libraries/stdlib/java:strings",
         "@maven//:com_google_code_gson_gson",
    ],
    main_class = "HelloJson",
    tags = [java_tag],
)

genquery(
    name = "java_json_deps",
    expression = "deps(//greeter:java_json)",
    scope = [":java_json"],
    tags = [java_tag],
)

genquery(
    name = "python_json_deps",
    expression = "deps(//greeter:python_json)",
    scope = [":python_json"],
    tags = [python_tag],
)

greeter(
    name = "bazel",
    username = "Nick"
)
```

Here, we've defined a new target, `//greeter:bazel`, which uses our `greeter` rule to produce a greeting for "Nick".
Let's build our new target to see the output file it produces.

```sh
$ bazelisk build //greeter:bazel
INFO: Analyzed target //greeter:bazel (5 packages loaded, 7 targets configured).
INFO: Found 1 target...
Target //greeter:bazel up-to-date:
  bazel-bin/greeter/bazel
INFO: Elapsed time: 7.068s, Critical Path: 0.02s
INFO: 2 processes: 2 internal.
INFO: Build completed successfully, 2 total actions

$ cat bazel-bin/greeter/bazel
Hello, Nick
```

Now we need to create a version that produces a greeting in JSON format.
Instead of hardcoding the string into our rule, let's make a template that we can use to format the greeting.

### Template Files

For complex output files, it's often easier to use a template file that we can fill in with the appropriate values.
Let's create a new rule that uses a template file to produce a JSON greeting.

```sh
touch rules/json_greeter.bzl
```

Now we can define our `json_greeter` rule.

```python
"""
A build rule which generates a JSON file with a greeting to a specified user.
"""

def _json_greeter_impl(ctx):
    out = ctx.actions.declare_file(ctx.label.name + ".json")
    ctx.actions.expand_template(
        output = out,
        template = ctx.file._template,
        substitutions = {"%{username}": ctx.attr.username},
    )

    return [DefaultInfo(files = depset([out]))]

json_greeter = rule(
    implementation = _json_greeter_impl,
    attrs = {
        "username": attr.string(
            mandatory = True,
        ),
        "_template": attr.label(
            allow_single_file = True,
            default = "greeting.json.tpl",
        ),
    },
)
```

This rule introduces a few new concepts:

- `mandatory = True` indicates that the `username` attribute must be provided when the rule is used.
  If it is not provided, Bazel will raise an error when the target is analyzed.
- The `_template` attribute is a file label that points to the template file to use.
  The leading underscore indicates that this is a private attribute.
- `allow_single_file = True` indicates that the attribute must point to a single file.
  This is useful for file attributes that should not accept directories or multiple files.
  This is a common pattern for single files, since you will no longer need to perform list indexing to access the file.
- `default = "greeting.json.tpl"` sets the default value of the `_template` attribute to a file named `greeting.json.tpl` in the same package as the rule target.
  This allows users of the rule to omit the attribute if they want to use the default template.
- `ctx.actions.expand_template` takes a template file, performs string substitutions, and writes the result to the output file.
  The `substitutions` parameter is a dictionary mapping strings in the template to their replacements.
  In this case, we're replacing `%{username}` in the template with the value of the `username` attribute.

Now we need to create the template file that our rule will use.

```sh
touch rules/greeting.json.tpl
```

Now we can define the contents of our template file.

```json
{
  "greeting": "Hello, %{username}"
}
```

To make sure the default template file is available, we'll need to export it from the `rules` package.

```python
"""
Example usage of our custom rules.
"""

load(":noop.bzl", "noop_binary")
load(":print.bzl", "print_binary")
load(":hello.bzl", "hello")
load(":hello_temp.bzl", "hello_temp")

noop_binary(name = "noop")

print_binary(
    name = "print",
    tags = ["tag1", "tag2", "tag3"],
)

hello(
    name = "hello_world"
)

hello(
    name = "hello_world_again"
)

alias(
    name = "hello_again",
    actual = ":hello_world_again"
)

hello_temp(
    name = "hello_world_temp"
)

exports_files(
    srcs = ["greeting.json.tpl"],
    visibility = ["//visibility:public"],
)
```

Now we can update `greeter/BUILD` to use our new rule:

```python
"""
Greet people in multiple languages!
"""

load("@rules_java//java:defs.bzl", "java_binary")
load("@rules_python//python:py_binary.bzl", "py_binary")
load("//:tags.bzl", "java_tag", "python_tag")
load("//rules:greeter.bzl", "greeter")
load("//rules:json_greeter.bzl", "json_greeter")

py_binary(
    name = "python",
    srcs = [
        "hello.py",
    ],
    deps = [
        "//libraries/stdlib/python:strings",
    ],
    main = "hello.py",
    tags = [python_tag],
)

py_binary(
    name = "python_json",
    srcs = [
        "hellojson.py",
    ],
    deps = [
        "//libraries/stdlib/python:strings",
        "@pypi//json_lineage:pkg"
    ],
    main = "hellojson.py",
    tags = [python_tag],
)

java_binary(
    name = "java",
    srcs = [
        "Hello.java",
    ],
    deps = [
        "//libraries/stdlib/java:strings",
    ],
    main_class = "Hello",
    tags = [java_tag],
)

java_binary(
    name = "java_json",
    srcs = [
        "HelloJson.java",
    ],
    deps = [
        "//libraries/stdlib/java:strings",
         "@maven//:com_google_code_gson_gson",
    ],
    main_class = "HelloJson",
    tags = [java_tag],
)

genquery(
    name = "java_json_deps",
    expression = "deps(//greeter:java_json)",
    scope = [":java_json"],
    tags = [java_tag],
)

genquery(
    name = "python_json_deps",
    expression = "deps(//greeter:python_json)",
    scope = [":python_json"],
    tags = [python_tag],
)

greeter(
    name = "bazel",
    username = "Nick"
)

json_greeter(
    name = "bazel_json",
    username = "Nick"
)
```

Let's build our new target to see the output file it produces.

```sh
$ bazelisk build //greeter:bazel_json
INFO: Analyzed target //greeter:bazel_json (6 packages loaded, 8 targets configured).
INFO: Found 1 target...
Target //greeter:bazel_json up-to-date:
  bazel-bin/greeter/bazel_json.json
INFO: Elapsed time: 7.290s, Critical Path: 0.02s
INFO: 2 processes: 2 internal.
INFO: Build completed successfully, 2 total actions

$ cat bazel-bin/greeter/bazel_json.json
{
  "greeting": "Hello, Nick"
}
```

Congratulations!
We've now implemented the same functionality as our original greeter programs, but this time using custom Bazel rules.
Now that we've written a few rules, let's see how they can be used as dependencies.

## Providers

As we build artifacts with our rules, we may want to share information about those artifacts with other rules.
For example, we may need to communicate our transitive dependencies or other metadata about our outputs.
This is done with [providers](https://bazel.build/rules/lib/builtins/Provider).

Let's see how [providers](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#provider) work by creating a new rule that passes along a number to its dependencies.

```sh
touch rules/product.bzl
```

And now we can define our `product` rule.

```python
"""
Generates the product of arguments of dependencies.
"""

NumberInfo = provider(doc = "", fields = ["number"])

def _product_impl(ctx):
    result = ctx.attr.number
    for dep in ctx.attr.deps:
        if NumberInfo in dep:
            result = result * dep[NumberInfo].number
    ctx.actions.write(output = ctx.outputs.out, content = str(result))

    # Return the provider with result, visible to other rules.
    return [NumberInfo(number = result)]

_product = rule(
    implementation = _product_impl,
    attrs = {
        "number": attr.int(default = 1),
        "deps": attr.label_list(),
        "out": attr.output(),
    },
)

def product(**kwargs):
    _product(out = "{name}.product".format(**kwargs), **kwargs)
```

This rule introduces several new concepts:

- `**kwargs` allows us to pass through all of the attributes defined in `_product` when we call `product`.
  This allows us to set the `out` attribute automatically based on the target name.
- `provider` defines a new provider type.
    Here, we've defined a `NumberInfo` provider that has a single field, `number` we'll use to pass along an integer value.
- `attr.int` defines an integer attribute.
  Here, we've defined a `number` attribute that defaults to `1`.
- `ctx.attr.deps` is a list of labels that the target depends on.
  This is similar to the `deps` attribute we've seen in other rules.

Now we can update `rules/BUILD` to use our new rule:

```python
"""
Example usage of our custom rules.
"""

load(":noop.bzl", "noop_binary")
load(":print.bzl", "print_binary")
load(":hello.bzl", "hello")
load(":hello_temp.bzl", "hello_temp")
load(":product.bzl", "product")

noop_binary(name = "noop")

print_binary(
    name = "print",
    tags = ["tag1", "tag2", "tag3"],
)

hello(
    name = "hello_world"
)

hello(
    name = "hello_world_again"
)

alias(
    name = "hello_again",
    actual = ":hello_world_again"
)

hello_temp(
    name = "hello_world_temp"
)

exports_files(
    srcs = ["greeting.json.tpl"],
    visibility = ["//visibility:public"],
)

product(
    name = "two",
    number = 2
)

product(
    name = "three",
    number = 3
)

product(
    name = "six",
    deps = [
        ":two",
        ":three"
    ]
)

product(
    name = "twenty_four",
    number = 4,
    deps = [
        ":six"
    ]
)
```

So far, we've incrementally built targets as we've added their rules.
Now that we've added several targets, let's build the last one to see the final result.
Bazel will automatically build the dependencies of the target as needed.
In previous lessons, we've seen this visually with `bazelisk query`.
Under the hood, Bazel is using the same mechanism to understand the relationships between targets and how to build incremental results towards out final goal.

```sh
$ bazelisk build //rules:twenty_four
INFO: Analyzed target //rules:twenty_four (5 packages loaded, 10 targets configured).
INFO: Found 1 target...
Target //rules:twenty_four up-to-date:
  bazel-bin/rules/twenty_four.product
INFO: Elapsed time: 7.211s, Critical Path: 0.02s
INFO: 2 processes: 2 internal.
INFO: Build completed successfully, 2 total actions

$ cat bazel-bin/rules/twenty_four.product
24
```

We've now built a rule which can pass information down to its dependencies using providers.
This is a powerful mechanism that allows us to build complex rules that can share information with each other.
As a result, we've hit all of the major concepts needed to write custom Bazel rules which are not runnable binaries or tests.
We'll cover those in future lessons.

## State of the Repo

Now that we've added a significant amount of functionality to our repository, let's take a look at the state of the repo:

```sh
bazelisk query "//..." --output=graph --nograph:factored > visualizations/src/custom_rules_graph_unfactored.gv
dot -Tpng < visualizations/src/custom_rules_graph_unfactored.gv > visualizations/out/custom_rules_graph_unfactored.png
```

Which generates:

[![The overall graph of our repository- showing the new nodes for our rule targets](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/custom_rules_graph_unfactored.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/custom_rules_graph_unfactored.png)

Most of the new nodes don't have any dependencies, since our rules are mostly independent of each other.
However, we can see that our `//rules:twenty_four` target has a direct dependency on `//rules:six`, which transitively depends on `//rules:two` and `//rules:three`.
As we write more complex rules and compose more interesting functionality, we'll see more interdependencies between our targets.

To compare your progress, you can view [these changes on GitHub](https://github.com/nnichols/bite-sized-bazel/tree/v7).

[Previous - Lesson 6: General Rules](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-6:-General-Rules)
|
[Next - Lesson 8: Build Tools](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-8:-Build-Tools)

## Further Reading

- [General Rule Reference](https://bazel.build/reference/be/general)
- [General Function Reference](https://bazel.build/reference/be/functions)
- [Common Definitions Guide](https://bazel.build/reference/be/common-definitions)
- [Bazel Rules Tutorial](https://bazel.build/rules/rules-tutorial)
- [Starlark Language Reference](https://bazel.build/rules/language)
- [Starlark Style Guide](https://bazel.build/rules/bzl-style)
- [Example Rules Repository](https://github.com/bazelbuild/examples/tree/HEAD/rules)
- [Build API Reference](https://bazel.build/rules/lib/overview)
- [Bazel Actions](https://bazel.build/rules/lib/builtins/actions)
