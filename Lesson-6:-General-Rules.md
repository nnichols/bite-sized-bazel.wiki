# General Rules

So far, we've used language-specific [rules](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#rule) like `java_library` and `py_binary` to build our code.
Bazel also provides a set of general-purpose rules that can be used for a variety of tasks, regardless of the programming language.
These rules are foundational building blocks that will be useful in many different scenarios.Unlike the language specific rules we installed in `MODULE.bazel`, the general rules can be used in BUILD files without needing to be loaded first.

## Filegroup

The first general rule is one that we've already encountered: `filegroup`.
`filegroup` is a basic rule that creates a target representing a group of source files.
We used `filegroup` back in [Lesson 2](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-2:-Creating-Packages) to create the first target in our `hello_world` package:

```python
filegroup(
    name = "demo",
    srcs = ["hello_world.md"],
    visibility = [
        "//visibility:public",
    ],
)
```

### Glob

We've also seen how to use the `glob` function to include multiple files in a `filegroup`, like we did in the `hello_world/inner_world` package:

```python
filegroup(
    name = "documentation",
    srcs = glob(
        ["*.md"]
    ),
)
```

This is most commonly used to group together source code files that are passed as the `srcs` attribute to other rules, but it can also be used to create targets that represent any set of files in your workspace.

### Exports Files

Back in [Lesson 4,](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-4:-Dependency-Management) we added a BUILD file ate the root of our directory to define the lock file used for dependencies loaded from Maven Central.
In that example, we used the `filegroup` we previously learned about to create a target that included the `maven_install.json` file with the same name.
In this case, we actually didn't need to create a file group at all, since all we wanted to do was make the file available to the MODULE file.
Bazel also provides a more specialized function called `exports_files` that is specifically designed for this purpose.

Let's update our root BUILD file to use `exports_files` instead of `filegroup`:

```python
exports_files(
    srcs = ["maven_install.json"],
    visibility = ["//visibility:public"],
)
```

This allows us to reference the file directly in our MODULE file without needing to create an intermediate target.
While referencing the file still uses the `//:maven_install.json` label, we can see that it's no longer a target displayed by `query`:

```bash
$ bazelisk query //...
//:python_requirements
//:python_requirements.test
//:python_requirements.update
//:python_requirements_test
//collector:demo
//greeter:java
//greeter:java_json
//greeter:python
//greeter:python_json
//hello_world:demo
//hello_world/inner_world:documentation
//libraries/stdlib/java:string_test_class
//libraries/stdlib/java:strings
//libraries/stdlib/java:strings_test
//libraries/stdlib/python:strings
//libraries/stdlib/python:strings_test
```

## Alias

As Bazel projects grow in size and complexity, the package structure can become deep and nested.
When we want to give a shorter or easier to remember name to a target, we can use the `alias` rule.
For example, let's say that `//hello_world/inner_world:documentation` is a target that we want to reference frequently, but we don't want to type out the full label every time.
We can create an alias for it in the `hello_world` package to provide `docs` as a shorthand:

```python
"""
This is an example build file which creates a named target for multiple files.
"""

package(default_visibility = ["//visibility:public"])

filegroup(
    name = "documentation",
    srcs = glob(
        ["*.md"]
    ),
)

alias(
    name = "docs",
    actual = ":documentation"
)
```

And by querying the `hello_world` package, we can see that the alias has been created:

```bash
$ bazelisk query //hello_world/...
//hello_world:demo
//hello_world/inner_world:docs
//hello_world/inner_world:documentation
```

## Genrule

`genrule` is used to build one or more files using a custom shell command.
This is powerful for short, simple tasks, but first class rules for specific tasks are generally preferred when available.
For example, we should use `java_library` to compile Java code instead of using `genrule` to call `javac` directly- the rules in `rules_java` handle many edge cases and platform specific details that would be difficult to manage manually and correctly.
However, `genrule` can be useful for small tasks like file transformation.
For example, let's aggregate all of the documentation files that we just aliases as `//hello_world/inner_world:docs` into a single file using the `cat`:

```python
genrule(
    name = "concat_docs",
    srcs = [
        ":docs",
    ],
    outs = ["concatenated.txt"],
    cmd = "cat $(locations :docs) > $@",
)
```

In the above, notice that we use `$(locations :docs)` to refer to the input files, and `$@` to refer to the output file.
This allows Bazel to correctly locate the source files and manage the output file.
Now lets build the target:

```bash
$ bazelisk build //hello_world/inner_world:concat_docs
INFO: Analyzed target //hello_world/inner_world:concat_docs (6 packages loaded, 12 targets configured).
INFO: Found 1 target...
Target //hello_world/inner_world:concat_docs up-to-date:
  bazel-bin/hello_world/inner_world/concatenated.txt
INFO: Elapsed time: 0.660s, Critical Path: 0.22s
INFO: 2 processes: 1 internal, 1 darwin-sandbox.
INFO: Build completed successfully, 2 total actions
```

Now that the concatenated file has been built, we can find it in the `bazel-bin` directory:

```bash
$ cat bazel-bin/hello_world/inner_world/concatenated.txt
# A File

I belong to the inner world.
# Another File

Just another file in the inner world.
```

## Tags

Before we talk about more general rules, let's take a moment to discuss `tags`.
`tags` is an attribute supported by most Bazel rules, which allows you to attach arbitrary string labels to targets.
Several tags are conventionally used by Bazel; for example, the `"small"` tag we indicated with the `size` attribute in our test targets in [Lesson 5](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-5:-Executing-Tests) was attached as a tag.
Tags can be inlined as strings, or can be loaded from [`.bzl`](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#bzl-file) files.
Before we continue, let's create a `tags.bzl` file in the root of our repository to define some common tags we'll use later:

```python
"""
Stores definitions for common tags.
"""

# Language Specific Tags
java_tag = "java"
python_tag = "python"
```

Now that we can reference these tags, let's add them to each of our language specific targets.
For example, in `greeter/BUILD.bazel`, we can update it to include the `java` and `python` tags:

```python
"""
Greet people in multiple languages!
"""

load("@rules_java//java:defs.bzl", "java_binary")
load("@rules_python//python:py_binary.bzl", "py_binary")
load("//:tags.bzl", "java_tag", "python_tag")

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
```

## Test Suite

`test_suite` is a rule for grouping tests together into useful collections for humans.
Under the hood, Bazel will expand the test suite into the individual test targets it contains, and run them individually.
Test suites rules can be built a few different ways.
To start, let's build a test suite that looks up tests in a package by tag.
In `libraries/stdlib/python/BUILD.bazel`, let's add a test suite that includes all tests tagged as `"small"`:

```python
test_suite(
    name = "small_tests",
    tags = ["small"]
)
```

Now we'll run these tests using the test suite label:

```bash
$ bazelisk test //libraries/stdlib/python:small_tests
INFO: Analyzed target //libraries/stdlib/python:strings_test (80 packages loaded, 3491 targets configured).
INFO: Found 1 test target...
Target //libraries/stdlib/python:strings_test up-to-date:
  bazel-bin/libraries/stdlib/python/strings_test
INFO: Elapsed time: 3.184s, Critical Path: 2.16s
INFO: 3 processes: 4 action cache hit, 1 internal, 2 darwin-sandbox.
INFO: Build completed successfully, 3 total actions
//libraries/stdlib/python:strings_test                                   PASSED in 1.8s

Executed 1 out of 1 test: 1 test passes.
```

And, before continuing, let's add a similar test suite to `libraries/stdlib/java/BUILD.bazel`:

```python
test_suite(
    name = "small_tests",
    tags = ["small"],
)
```

So far, we've always ran our Python and our Java tests separately.
But now that we have test suites in both packages, we can create a higher level test suite that refers to the tests by label.
To do that, let's create a new `BUILD.bazel` file to group our standard library tests together at `libraries/stdlib/BUILD.bazel`:

```python
"""
Build targets that span all Standard libraries.
"""

test_suite(
    name = "string_tests",
    tests = [
        "//libraries/stdlib/java:strings_test",
        "//libraries/stdlib/python:strings_test",
    ],
)

test_suite(
    name = "small_tests",
    tests = [
        "//libraries/stdlib/java:small_tests",
        "//libraries/stdlib/python:small_tests",
    ],
)
```

Now we can run all of our standard library tests together:

```bash
$ bazelisk test //libraries/stdlib:small_tests
INFO: Analyzed 2 targets (97 packages loaded, 4391 targets configured).
INFO: Found 2 test targets...
INFO: Elapsed time: 10.401s, Critical Path: 2.40s
INFO: 18 processes: 20 action cache hit, 3 internal, 9 darwin-sandbox, 6 worker.
INFO: Build completed successfully, 18 total actions
//libraries/stdlib/python:strings_test                          (cached) PASSED in 1.8s
//libraries/stdlib/java:strings_test                                     PASSED in 0.2s

Executed 1 out of 2 tests: 2 tests pass.
```

In this example, we can see that both tests executed successfully.
However, notice that the Python test was cached, since it had already been run and its dependencies have not changed.
We'll talk more about this in a future lesson.

## Genquery

`genquery` is a rule that generates a target by querying the target graph.
These queries are similar to the ones we can run with the `query` command, but require us to specify the scope instead of assuming the entire workspace.
This can be useful for creating targets that represent a dynamic set of dependencies.
For example, let's update the `BUILD.bazel` file in the greeter package to report the dependencies of `//greeter:python_json` and `//greeter:java_json`:

```python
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
```

As we saw earlier, we can tag these targets with the appropriate language tags.
Let's build them to see the results:

```bash
$ bazelisk build //greeter:java_json_deps
INFO: Analyzed target //greeter:java_json_deps (33 packages loaded, 7 targets configured).
INFO: Found 1 target...
Target //greeter:java_json_deps up-to-date:
  bazel-bin/greeter/java_json_deps
INFO: Elapsed time: 7.562s, Critical Path: 0.01s
INFO: 1 process: 1 action cache hit, 1 internal.
INFO: Build completed successfully, 1 total action

$ cat bazel-bin/greeter/java_json_deps
//greeter:HelloJson.java
//greeter:java_json
//libraries/stdlib/java:Strings.java
//libraries/stdlib/java:strings
@@bazel_skylib+//:LICENSE
@@bazel_skylib+//:license
@@bazel_skylib+//rules/private:is_windows
@@bazel_tools//src/conditions:windows
@@bazel_tools//src/main/cpp/util:blaze_exit_code
@@bazel_tools//src/main/cpp/util:errors
@@bazel_tools//src/main/cpp/util:errors.h
@@bazel_tools//src/main/cpp/util:errors_posix.cc
@@bazel_tools//src/main/cpp/util:errors_windows.cc
@@bazel_tools//src/main/cpp/util:exit_code.h
@@bazel_tools//src/main/cpp/util:file.cc
@@bazel_tools//src/main/cpp/util:file.h
@@bazel_tools//src/main/cpp/util:file_platform.h
@@bazel_tools//src/main/cpp/util:file_posix.cc
@@bazel_tools//src/main/cpp/util:file_windows.cc
@@bazel_tools//src/main/cpp/util:filesystem
@@bazel_tools//src/main/cpp/util:logging
@@bazel_tools//src/main/cpp/util:logging.cc
@@bazel_tools//src/main/cpp/util:logging.h
@@bazel_tools//src/main/cpp/util:path.cc
@@bazel_tools//src/main/cpp/util:path.h
@@bazel_tools//src/main/cpp/util:path_platform.h
@@bazel_tools//src/main/cpp/util:path_posix.cc
@@bazel_tools//src/main/cpp/util:path_windows.cc
@@bazel_tools//src/main/cpp/util:port
@@bazel_tools//src/main/cpp/util:port.cc
@@bazel_tools//src/main/cpp/util:port.h
@@bazel_tools//src/main/cpp/util:strings
@@bazel_tools//src/main/cpp/util:strings.cc
@@bazel_tools//src/main/cpp/util:strings.h
@@bazel_tools//src/main/native/windows:file.cc
@@bazel_tools//src/main/native/windows:file.h
@@bazel_tools//src/main/native/windows:lib-file
@@bazel_tools//src/main/native/windows:util.cc
@@bazel_tools//src/main/native/windows:util.h
@@bazel_tools//src/tools/launcher:launcher_maker
@@bazel_tools//src/tools/launcher:launcher_maker.cc
@@bazel_tools//third_party/def_parser:def_parser
@@bazel_tools//third_party/def_parser:def_parser.cc
@@bazel_tools//third_party/def_parser:def_parser.h
@@bazel_tools//third_party/def_parser:def_parser_lib
@@bazel_tools//third_party/def_parser:def_parser_main.cc
@@bazel_tools//tools/build_defs/build_info:java_build_info
@@bazel_tools//tools/build_defs/build_info/templates:non_volatile_file.properties.template
@@bazel_tools//tools/build_defs/build_info/templates:redacted_file.properties.template
@@bazel_tools//tools/build_defs/build_info/templates:volatile_file.properties.template
@@bazel_tools//tools/cpp:current_cc_toolchain
@@bazel_tools//tools/cpp:empty_lib
@@bazel_tools//tools/cpp:link_extra_lib
@@bazel_tools//tools/cpp:link_extra_libs
@@bazel_tools//tools/cpp:malloc
@@bazel_tools//tools/cpp:toolchain_type
@@bazel_tools//tools/def_parser:def_parser
@@bazel_tools//tools/def_parser:no_op.bat
@@bazel_tools//tools/jdk:current_java_toolchain
@@bazel_tools//tools/jdk:java_plugins_flag_alias
@@bazel_tools//tools/jdk:launcher_flag_alias
@@bazel_tools//tools/jdk:runtime_toolchain_type
@@bazel_tools//tools/jdk:toolchain_type
@@bazel_tools//tools/launcher:is_host
@@bazel_tools//tools/launcher:launcher
@@bazel_tools//tools/launcher:launcher_maker
@@bazel_tools//tools/launcher:launcher_toolchain_type
@@platforms//cpu:aarch64
@@platforms//cpu:cpu
@@platforms//os:os
@@platforms//os:osx
@@platforms//os:windows
@@rules_cc+//cc:current_cc_toolchain
@@rules_java+//:LICENSE
@@rules_java+//:license
@@rules_java+//java/bazel/rules:java_stub_template.txt
@@rules_java+//toolchains:current_java_toolchain
@@rules_jvm_external+//private/tools/java/com/github/bazelbuild/rules_jvm_external:ByteStreams.java
@@rules_jvm_external+//private/tools/java/com/github/bazelbuild/rules_jvm_external:Coordinates.java
@@rules_jvm_external+//private/tools/java/com/github/bazelbuild/rules_jvm_external:Hasher.java
@@rules_jvm_external+//private/tools/java/com/github/bazelbuild/rules_jvm_external:rules_jvm_external
@@rules_jvm_external+//private/tools/java/com/github/bazelbuild/rules_jvm_external/jar:AddJarManifestEntry
@@rules_jvm_external+//private/tools/java/com/github/bazelbuild/rules_jvm_external/jar:AddJarManifestEntry.java
@@rules_jvm_external+//private/tools/java/com/github/bazelbuild/rules_jvm_external/zip:StableZipEntry.java
@@rules_jvm_external+//private/tools/java/com/github/bazelbuild/rules_jvm_external/zip:zip
@@rules_jvm_external+//settings:stamp_manifest
@@rules_jvm_external++maven+com_google_code_gson_gson_2_13_2//file:file
@@rules_jvm_external++maven+com_google_code_gson_gson_2_13_2//file:v1/com/google/code/gson/gson/2.13.2/gson-2.13.2.jar
@@rules_jvm_external++maven+com_google_code_gson_gson_sources_2_13_2//file:file
@@rules_jvm_external++maven+com_google_code_gson_gson_sources_2_13_2//file:v1/com/google/code/gson/gson/2.13.2/gson-2.13.2-sources.jar
@@rules_jvm_external++maven+com_google_errorprone_error_prone_annotations_2_41_0//file:file
@@rules_jvm_external++maven+com_google_errorprone_error_prone_annotations_2_41_0//file:v1/com/google/errorprone/error_prone_annotations/2.41.0/error_prone_annotations-2.41.0.jar
@@rules_jvm_external++maven+com_google_errorprone_error_prone_annotations_sources_2_41_0//file:file
@@rules_jvm_external++maven+com_google_errorprone_error_prone_annotations_sources_2_41_0//file:v1/com/google/errorprone/error_prone_annotations/2.41.0/error_prone_annotations-2.41.0-sources.jar
@@rules_jvm_external++maven+maven//:com/google/code/gson/gson/2.13.2/gson-2.13.2-sources.jar
@@rules_jvm_external++maven+maven//:com/google/code/gson/gson/2.13.2/gson-2.13.2.jar
@@rules_jvm_external++maven+maven//:com/google/errorprone/error_prone_annotations/2.41.0/error_prone_annotations-2.41.0-sources.jar
@@rules_jvm_external++maven+maven//:com/google/errorprone/error_prone_annotations/2.41.0/error_prone_annotations-2.41.0.jar
@@rules_jvm_external++maven+maven//:com_google_code_gson_gson
@@rules_jvm_external++maven+maven//:com_google_code_gson_gson_2_13_2_extension
@@rules_jvm_external++maven+maven//:com_google_code_gson_gson_sources_2_13_2_extension
@@rules_jvm_external++maven+maven//:com_google_errorprone_error_prone_annotations
@@rules_jvm_external++maven+maven//:com_google_errorprone_error_prone_annotations_2_41_0_extension
@@rules_jvm_external++maven+maven//:com_google_errorprone_error_prone_annotations_sources_2_41_0_extension
@@rules_license+//licenses/spdx:Apache-2.0
```

## State of the Repo

Now that we've added a significant amount of functionality to our repository, let's take a look at the state of the repo:

```sh
bazelisk query "//..." --output=graph --nograph:factored > visualizations/src/default_rules_graph_unfactored.gv
dot -Tpng < visualizations/src/default_rules_graph_unfactored.gv > visualizations/out/default_rules_graph_unfactored.png
```

Which generates:

[![The overall graph of our repository- showing new links between all of the aliases, test suites, and generated rules we've codified](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/default_rules_graph_unfactored.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/default_rules_graph_unfactored.png)

Notably, we can see a few major changes:

- Now that the `maven_install.json` file is being exported with `exports_files`, it no longer appears as a target in the graph.
- Aliases depend upon the targets they reference, creating a new layer in the graph.
- Test suites depend upon the tests they include, creating new layers in the graph.

As our software grows, the graph will continue to grow to help us visualize the complexity of our builds and their interdependencies.
The default rules we've explored in this lesson are foundational building blocks that will be useful in many different scenarios, and we'll see how we can compose to make our own rules in the future.

To compare your progress, you can view [these changes on GitHub](https://github.com/nnichols/bite-sized-bazel/tree/v6).

[Previous - Lesson 5: Executing Tests](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-5:-Executing-Tests)
|
[Next - Lesson 7: Authoring Rules](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-7:-Authoring-Rules)

## Further Reading

- [General Rule Reference](https://bazel.build/reference/be/general)
- [General Function Reference](https://bazel.build/reference/be/functions)
