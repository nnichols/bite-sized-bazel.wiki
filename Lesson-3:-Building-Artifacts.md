# Building Artifacts

Bazel is a declarative tool that describes the [**artifacts**](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#artifact) we'd like to create.
This is different from other tools you may have used in the past to compile code and execute tests.
For example, [Make](https://www.gnu.org/software/make/) is a tool which gives names to the sequences of actions and intermediate files needed to compile source code into a target.
Makefiles also frequently use the `.PHONY` label to generate scripts whose primary purpose are side-effects: for example, executing a static analysis tool or removing temp files.
For that reason, Makefile is generally imperative.

In Bazel, we primarily declare what we want to build (e.g. a JAR, an executable binary) using [**rules**](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#rule).
Rules generally list their **sources**, which are files within our own package, and **dependencies**, which are targets from other packages.
We can then build the artifact described by our rule, and Bazel will take care of the following:

- Loading the relevant BUILD file for that target we want to build
- Analyzing both the sources, dependencies, and rules to build an action graph
- Executing the build actions necessary to satisfy the graph and produce the artifact(s) we requested

Let's see how this works in practice.

## The Build Command

The primary command we'll use to build artifacts in Bazel is `build`.
Let's try building the `//hello_world:demo` target that we wrote in [Lesson 2:](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-2:-Creating-Packages)

```sh
$ bazelisk build //hello_world:demo
INFO: Analyzed target //hello_world:demo (5 packages loaded, 8 targets configured).
INFO: Found 1 target...
Target //hello_world:demo up-to-date (nothing to build)
INFO: Elapsed time: 6.370s, Critical Path: 0.01s
INFO: 1 process: 1 internal.
INFO: Build completed successfully, 1 total action
```

As you can see, Bazel successfully analyzed our target and determined that nothing needed to be built.
That's because the rule we used `filegroup` only gathers its arguments under a label- it doesn't need to actually build them into a binary.
Let's practice this command by also building the `//hello_world/inner_world:documentation` and `//collector:demo` targets:

```sh
$ bazelisk build //hello_world/inner_world:documentation
INFO: Analyzed target //hello_world/inner_world:documentation (5 packages loaded, 9 targets configured).
INFO: Found 1 target...
Target //hello_world/inner_world:documentation up-to-date (nothing to build)
INFO: Elapsed time: 6.754s, Critical Path: 0.01s
INFO: 1 process: 1 internal.
INFO: Build completed successfully, 1 total action

$ bazelisk build //collector:demo
ERROR: ~/bite-sized-bazel/collector/BUILD:5:10: in filegroup rule //collector:demo: Visibility error:
target '//hello_world:demo' is not visible from
target '//collector:demo'
Recommendation: modify the visibility declaration if you think the dependency is legitimate. For more info see https://bazel.build/concepts/visibility
ERROR: ~/bite-sized-bazel/collector/BUILD:5:10: in filegroup rule //collector:demo: Visibility error:
target '//hello_world/inner_world:documentation' is not visible from
target '//collector:demo'
Recommendation: modify the visibility declaration if you think the dependency is legitimate. For more info see https://bazel.build/concepts/visibility
ERROR: ~/bite-sized-bazel/collector/BUILD:5:10: Analysis of target '//collector:demo' failed
ERROR: Analysis of target '//collector:demo' failed; build aborted
INFO: Elapsed time: 6.803s, Critical Path: 0.01s
INFO: 1 process: 1 internal.
ERROR: Build did NOT complete successfully
```

Now we have our first build error.
Let's see what's incorrect.

```sh
ERROR: ~/bite-sized-bazel/collector/BUILD:5:10: in filegroup rule //collector:demo: Visibility error:
target '//hello_world/inner_world:documentation' is not visible from
target '//collector:demo'
```

This means the `//collector:demo` target can't load the dependent target `//hello_world/inner_world:documentation`, because we haven't made the target visible to other packages.
We can see the same error was also emitted for the `//hello_world:demo` dependency.

### Visibility

Like most programming languages, Bazel has a concept for public and private functionality- in this case, it's called [visibility](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#visibility).
Many rules, like filegroup, assume by default that targets are intended for the internal implementation of a smaller set of public available targets used as the package's API.

Let's start by fixing the `//hello_world` BUILD file:

```python
"""
This is an example build file which creates a named target for a single file
"""

filegroup(
    name = "demo",
    srcs = ["hello_world.md"],
    visibility = [
        "//visibility:public",
    ],
)
```

Many rules accept a `visibility` argument, and we can supply the `public` visibility target from the internal visibility package.
Likewise, if we wanted to make sure this target was private, we could use `"//visibility:private"`.
As our BUILD files grow more and more complex, we may want an easier way to mark all of our targets with the same default visibility level.
Let's try that in the BUILD file for `//hello_world/inner_world`:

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
```

Now, we should be able to build `//collector/demo`.

```sh
$ bazelisk build //collector:demo
INFO: Analyzed target //collector:demo (1 packages loaded, 3 targets configured).
INFO: Found 1 target...
Target //collector:demo up-to-date (nothing to build)
INFO: Elapsed time: 0.094s, Critical Path: 0.00s
INFO: 1 process: 1 internal.
INFO: Build completed successfully, 1 total action
```

Now that we have some experience with the build command, let's build something we can execute.

## Installing Languages

One of Bazel's strengths is the ability to manage code, execute tests, and build artifacts written in multiple programming languages with a single tool.
For this tutorial, we'll build two programs that can greet us in their own language.
In this example, we'll be using both Python and Java.

Since many developers already have one or more of these languages already installed on their machine, and to make sure this guide provides version-locked examples, we'll be using `pyenv` and `jEnv` to manage both.
Please follow the installation instructions in their repositories.

- [pyenv Installation](https://github.com/pyenv/pyenv)
- [jEnv Installation](https://github.com/jenv/jenv)

### Python

To explicitly declare the Python version pyenv will use, we'll use the CLI to create a configuration file.

```sh
pyenv install 3.13.7
```

### Java

To explicitly declare the JDK jEnv will use, we'll create a configuration file.

```sh
jenv local 21.0.8
```

We'll then confirm that the `JAVA_HOME` shell variable is appropriately set:

```sh
$ jenv doctor
[OK]    JAVA_HOME variable probably set by jenv PROMPT
[OK]    Java binaries in path are jenv shims
[OK]    Jenv is correctly loaded
```

## Declaring Dependencies

Our previous builds used the `filegroup` rule which is a part of Bazel itself.
To compile code into executable binaries, we'll need to declare dependencies on the rules for our two programming languages.
We can install the [toolchains](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#toolchain) for Java and Python by updating our `MODULE.bazel` file:

```python
"""
The project's root module.
This declares what dependencies the entire project relies upon, and binds them to their version.
"""

module(
    name = "bite-sized-bazel",
    version = "1.0",
)

# Dependencies

## Rules used to compile Java code and produce executables/JARs
bazel_dep(
    name = "rules_java",
    version = "8.12.0",
)

## Rules to run Python code as a binary
bazel_dep(
    name = "rules_python",
    version = "1.6.1",
)
```

Both of these external repositories are provided by Bazel as an organization, so the installation is straightforward.
Now that we've declared our dependencies, let's install them locally:

```sh
bazelisk fetch
```

This command will run for a while, and will update `MODULE.bazel.lock` with the URL(s) where our dependencies could be located and a sha256 checksum we could use to verify them.
The last thing we need to do before we write some code is to configure Bazel's CLI.

Now, we need to tell Bazel which versions of Java and Bazel we plan on using.
This configuration could be passed as a command-line option, but it's easy to forget, important to remember, and long to type.
So, we'll create a [`.bazelrc`](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#bazelrc) file to configure how Bazel will behave by default.

```sh
touch .bazelrc
```

We'll then update it to include the following:

```sh
# We depend upon OpenJDK 21 and want to target that version for all builds
build --java_language_version=21
build --java_runtime_version=remotejdk_21

# We depend on Python 3 and want to target that version for all builds
build --host_force_python=PY3
build --python_version=PY3
```

## Writing, Building, and Running Code

Now that all of our tools and dependencies have been installed, let's write some code.
We'll write basic programs in both Java and Python that print greetings to stdout.
Let's create a `greeter` package to group these programs together:

```sh
mkdir greeter
touch greeter/BUILD
touch greeter/Hello.java
touch greeter/hello.py
```

Let's start with writing our Python program in `greeter/hello.py`:

```python
print("Hello from Python!")
```

And follow that up with a Java program in `greeter/Hello.java`:

```java
public class Hello {
    public static void main(String args[]) {
        System.out.println("Hello from Java!");
    }
}
```

Lastly, we'll need to write a BUILD file which can turn the uncompiled and uninterpreted code into an executable binary:

```python
"""
Greet people in multiple languages!
"""

load("@rules_java//java:defs.bzl", "java_binary")
load("@rules_python//python:py_binary.bzl", "py_binary")

py_binary(
    name = "python",
    srcs = [
        "hello.py",
    ],
    main = "hello.py",
)

java_binary(
    name = "java",
    srcs = [
        "Hello.java",
    ],
    main_class = "Hello",
)
```

In the above, we use the `load` function to load the `java_binary` rule from the `@rules_java//java:defs.bzl` module.
Likewise, we load the `py_binary` from the `@rules_python//python:py_binary.bzl` module.
These refer to the dependencies on `rules_java` and `rules_python` we added to the `MODULE.bazel` file earlier.
Most of the targets we've seen before have looked like `//hello_world:demo`.
These targets begin with `@rules_java` and `@rules_python` to indicate the targets following the `//` were loaded from another module.

Next, we call the `py_binary` to create a `:python` target, which loads `hello.py` as source code and will use that file as the main entry point when we execute it as a binary later.
Likewise the `java_binary` creates a `:java` target, which loads `Hello.java` as source code, and will use the `main` method of the `Hello` class as the entry point when we execute it as a binary later.

Now, we can build our targets:

```sh
$ bazelisk build //greeter:python
INFO: Analyzed target //greeter:python (79 packages loaded, 3468 targets configured).
INFO: Found 1 target...
Target //greeter:python up-to-date:
  bazel-bin/greeter/python
INFO: Elapsed time: 10.194s, Critical Path: 0.22s
INFO: 5 processes: 5 internal.
INFO: Build completed successfully, 5 total actions

$ bazelisk build //greeter:java
INFO: Analyzed target //greeter:java (38 packages loaded, 1177 targets configured).
INFO: Found 1 target...
Target //greeter:java up-to-date:
  bazel-bin/greeter/java
  bazel-bin/greeter/java.jar
INFO: Elapsed time: 2.171s, Critical Path: 1.67s
INFO: 8 processes: 5 internal, 2 darwin-sandbox, 1 worker.
INFO: Build completed successfully, 8 total actions
```

The output lets us know that we've produced the following files:

- `bazel-bin/greeter/python`
- `bazel-bin/greeter/java`
- `bazel-bin/greeter/java.jar`

Let's try running them!

```sh
$ bazel-bin/greeter/python
Hello from Python!

$ bazel-bin/greeter/java
Hello from Java!

# Alternatively
$ java -cp bazel-bin/greeter/java.jar Hello
Hello from Java!
```

Congratulations, you've built and executed your first two binaries with Bazel!
To see how that has impacted the overall graph of our project, let's run a query with unfactored graph output:

```sh
bazelisk query '//...' --output graph --nograph:factored > visualizations/src/basic_build_unfactored.graph
dot -Tpng < visualizations/src/basic_build_unfactored.gv > visualizations/out/basic_build_unfactored.png
```

Which renders as:

[![A graph relationship showing a dependency from the collector package to the hello world and hello world inner world packages. There are now two new targets to represent the Python and Java greeters, which are connected to nothing](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/basic_build_unfactored.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/basic_build_unfactored.png)

Since neither `//greeter:java` nor `//greeter:python` depend on or are depended on by any other targets, they aren't connected to other targets.
This means they can and will build in total isolation of each other.
Bazel generally refers to this property as **hermeticity**, and why we can easily co-locate source code for multiple languages in a single directory.
Generally, this would not happen in a real project, but Bazel can handle it if it does occur.
Packages are arbitrary units of organization of conceptually related targets, and we can use that to group code as we see fit.
As our project grows in complexity, we'll need to take care to intentionally organize our code and how visible it is to other packages.

To compare your progress, you can view [these changes on GitHub](https://github.com/nnichols/bite-sized-bazel/tree/v3).

[Previous - Lesson 2: Creating Packages](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-2:-Creating-Packages)
|
[Next - Lesson 4: Dependency Management](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-4:-Dependency-Management)

## Further Reading

- [Bazel Visibility](https://bazel.build/concepts/visibility)
- [jEnv](https://github.com/jenv/jenv)
- [pyenv](https://github.com/pyenv/pyenv)
- [Java Bazel Rules](https://bazel.build/reference/be/java)
- [Python Bazel Rules](https://bazel.build/reference/be/python)
