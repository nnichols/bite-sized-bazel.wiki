# Dependency Management

So far, the code we've written in this tutorial has been self-contained.
In the real world, this is rarely the case.
As we build software, it's natural to solve common problems and create reusable abstractions.
Further, we often rely on the work of other developers and other organizations that have published libraries and frameworks we'd like to use.
Today, we'll see how internal and external [dependencies](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#dependency) are managed in Bazel.

## Authoring Libraries

Most Bazel toolchains will contain functionality for creating shareable libraries in a reasonable format for the source language.
For this lesson, we'll extend the two binaries in the `greeter` package to write greetings based on command-line input.
Handling strings from the command line is a common need, so let's create a standard library for Python and one for Java.

### Internal Python Library

To begin, we'll need to create a package to host our library:

```sh
mkdir -p libraries/stdlib/python
touch libraries/stdlib/python/BUILD
touch libraries/stdlib/python/strings.py
```

Let's start with our Python file, and create a method `concatArray` which concatenates an array of strings.
As a reminder, this tutorial is primarily focused on teaching Bazel concepts, and not the Python programming language and its idioms.
In production use cases, the code and directory structure will be up to you.

```python
def concatArray(input):
    basis = ""
    for s in input:
        basis += s

    return basis
```

Now that we have a method, we need to update our BUILD file to make sure other packages and targets can depend upon it.
To write reusable libraries, we'll use the `py_library` rule from `rules_python`:

```python
"""
Builds consumable libraries for Python code.
"""
load("@rules_python//python:defs.bzl", "py_library")

package(default_visibility = ["//visibility:public"])

py_library(
    name = "strings",
    srcs = ["strings.py"],
)
```

As a reminder, we need to set the `visibility` to public to make sure targets in the `greeter` package can depend upon them.
Let's update the `py_binary` rule invocation we named `python` to declare a dependency on the target we just built:

```python
py_binary(
    name = "python",
    srcs = [
        "hello.py",
    ],
    deps = [
        "//libraries/stdlib/python:strings",
    ],
    main = "hello.py",
)
```

Now that we have established a build dependency on our Python string library, let's update `hello.py` to use it:

```python
import libraries.stdlib.python.strings as str
import sys

basis = "Hello, "

print(basis + str.concatArray(sys.argv[1:]))
```

Now our program should concatenate all of the arguments it receives from the command line into our greeting.
Let's build and run the target to test it out:

```sh
$ bazelisk build //greeter:python
Starting local Bazel server (8.3.1) and connecting to it...
INFO: Analyzed target //greeter:python (80 packages loaded, 3471 targets configured).
INFO: Found 1 target...
Target //greeter:python up-to-date:
  bazel-bin/greeter/python
INFO: Elapsed time: 16.160s, Critical Path: 0.22s
INFO: 5 processes: 5 internal.
INFO: Build completed successfully, 5 total actions

$ bazel-bin/greeter/python Bazel CLI
Hello, BazelCLI
```

Now that we've developed and used our first library, let's reinforce our mental muscle memory by doing the same thing in Java.

### Internal Java Library

To begin, we'll need to create a package to host our library.
For this guide, we'll locate it next to our Python library, but in a production application, you may want to follow your language's customs.

```sh
mkdir -p libraries/stdlib/java
touch libraries/stdlib/java/BUILD
touch libraries/stdlib/java/Strings.java
```

Let's start with our Java file, and create a class Strings which will house a static method `concatArray` which concatenates an array of strings.
As a reminder, this tutorial is primarily focused on teaching Bazel concepts, and not the Java programming language and its idioms.

```java
package libraries.stdlib;

public class Strings{
    public static String concatArray (String[] in){
        String basis = "";
        for (String s : in){
            basis = basis.concat(s);
        }
        return basis;
    }
}
```

Note that in Java, the directory structure can have a meaningful impact on the source code that is written.
In this case, the `package` statement is distinct from the concept of a package in Bazel.
It is possible to build seams in code that are not perfect reflections of Bazel packages and targets.
Depending on your needs, you may choose to organize code and the artifacts it compiles into many different ways.
For this tutorial, we'll stick to a similar pattern that we used for Python and update our BUILD file to reflect that.
In `rules_java`, we use the `java_library` rule to make shareable libraries:

```python
"""
Builds consumable libraries of static methods in Java.
"""
load("@rules_java//java:defs.bzl", "java_library")

package(default_visibility = ["//visibility:public"])

java_library(
    name = "strings",
    srcs = ["Strings.java"]
)
```

Let's update the `java_binary` rule invocation we named `java` to declare a dependency on the target we just built:

```python
java_binary(
    name = "java",
    srcs = [
        "Hello.java",
    ],
    deps = [
        "//libraries/stdlib/java:strings",
    ],
    main_class = "Hello",
)
```

Now that we have established a build dependency on our Java string library, let's update `Hello.java` to use it:

```java
import libraries.stdlib.Strings;

public class Hello {
    public static void main(String args[]) {
        String concatedArgs = Strings.concatArray(args);
        String basis = "Hello, ";

        System.out.println(basis.concat(concatedArgs));
    }
}
```

Now our program should concatenate all of the arguments it receives from the command line into our greeting.
Let's build and run the target to test it out:

```sh
$ bazelisk build //greeter:java
INFO: Analyzed target //greeter:java (0 packages loaded, 0 targets configured).
INFO: Found 1 target...
Target //greeter:java up-to-date:
  bazel-bin/greeter/java
  bazel-bin/greeter/java.jar
INFO: Elapsed time: 0.136s, Critical Path: 0.05s
INFO: 2 processes: 1 internal, 1 worker.
INFO: Build completed successfully, 2 total actions

$ bazel-bin/greeter/java Bazel CLI
Hello, BazelCLI
```

## External Dependencies

Now that we've built some internally usable dependencies, let's see how we can use artifacts from the broader Java and Python ecosystems.
Most Bazel toolchains contain functions to configure and declare dependencies on external artifacts.
To keep our builds reproducible, Bazel will generate lock files for both the first-class dependencies we declare as well as the transitive dependencies they depend upon.

The implementation of these rules, declaration of dependencies, as well as the encoding of the lock file, are reflections of the languages and ecosystems they interact with.
While working with external artifacts, artifact stores (like Pypi and Maven Central), and functionality outside of the code we write, there is a real possibility that our requests to Bazel can fail.
For example, while downloading artifacts from a remote repository, our connection could be lost or blocked.
In these cases, the underlying implementation of the Bazel rule will throw an exception, which is surfaced back to the user.
In these cases, Bazel will act as a messenger and faithfully record and report the problem surfaced by the external software.

As you run into these cases, it will be important to carefully read the output from Bazel commands to understand the nature of the root cause.
The quality of feedback and ease of resolution are representative of the external ecosystems Bazel interacts with.
This guide will walk through basic interactions with two publicly available artifact stores: [Maven Central](https://repo.maven.apache.org/maven2/) and [Pypi](https://pypi.org/).
Integrating with private, internal artifact stores, mirrors of the above repositories, and alternative artifact stores is possible, but is left as an exercise for the reader.

To begin, we'll interface with Maven to download [Google's Gson library.](https://github.com/google/gson)

### External Java Libraries

Bazel has a first-class dependency [`rules_jvm_external`](https://github.com/bazel-contrib/rules_jvm_external) to interact with Maven.
Let's update MODULE.bazel to add that dependency.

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

## Rules to download dependencies from Maven Central
bazel_dep(
    name = "rules_jvm_external",
    version = "6.8"
)

## Aliases local uses of `maven` to the rules defined by `rules_jvm_external`
maven = use_extension("@rules_jvm_external//:extensions.bzl", "maven")

# Defines the dependencies and source repositories we'd like to install from
maven.install(
    # Makes rules_jvm_external aware of other Bazel modules locally, or in the source code of dependencies
    known_contributing_modules = ["bite-sized-bazel", "protobuf"],
    # The file where rules_jvm_external stores how transitive dependencies were resolved
    lock_file = "//:maven_install.json",
    # The artifacts we've installed from Maven central
    artifacts = [
        "com.google.code.gson:gson:2.13.2", # JSON Encoding
    ],
    # Installs the source JAR alongside the artifact JAR
    fetch_sources = True,
    # The list of Maven repositories and mirrors we'll download dependencies from
    # This will be inspected and attempted in a top-down order
    repositories = [
        "https://repo1.maven.org/maven2",
        "https://maven-central.storage-download.googleapis.com/maven2/"
    ],
)

# Make Bazel aware of the artifacts and targets from Maven
use_repo(maven, "maven")

## Rules to run Python code as a binary
bazel_dep(
    name = "rules_python",
    version = "1.6.1",
)
```

Note that `"com.google.code.gson:gson:2.13.2"` is a string of the form `"< Maven groupId > : < Maven artifactId >: < Maven version >"`.
In this declaration, we can see that we're telling the `maven.install` rule that we'd like to use a target named `"//:maven_install.json"` as a lock file.
Let's create an empty file for Maven to write these results to, and a top-level BUILD file to declare that target:

```sh
touch maven_install.json
touch BUILD
```

The `maven_install.json` file will stay empty for now, but we need to add a target in our BUILD file for our dependencies to be loadable:

```python
# The file where rules_jvm_external stores how transitive dependencies were resolved
filegroup(
    name = "maven_install.json",
    srcs = [
        "maven_install.json",
    ],
    visibility = [
        "//visibility:public",
    ],
)
```

Now that all of the pieces are in place, let's download Gson and its transitive dependencies.
To do this we'll run a target that's defined in `rules_jvm_external`, which we aliased as `maven` in our MODULE file.
So far, all of our packages have belonged to the `bite-size-bazel` repo, so we've been able to ignore identifying in which repository our targets are defined.
To refer to targets in other repositories, we'll prefix the label with `@< repository name >`- in this case, `@maven`.
We'll also be using Bazel to build and execute a binary in a single pass with the [run command.](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#run-command)

```sh
$ bazelisk run @maven//:pin
INFO: Analyzed target @@rules_jvm_external++maven+maven//:pin (65 packages loaded, 577 targets configured).
INFO: Found 1 target...
Target @@rules_jvm_external++maven+unpinned_maven//:pin up-to-date:
  bazel-bin/external/rules_jvm_external++maven+unpinned_maven/pin
INFO: Elapsed time: 3.551s, Critical Path: 0.01s
INFO: 5 processes: 5 internal.
INFO: Build completed successfully, 5 total actions
INFO: Running command line: bazel-bin/external/rules_jvm_external++maven+unpinned_maven/pin rules_jvm_external++maven+unpinned_maven/unsorted_deps.json
Successfully pinned resolved artifacts for @maven, ~/bite-sized-bazel/maven_install.json is now up-to-date.
```

If we peek into the `maven_install.json` file now, we'll see all of the under-the-hood bookkeeping Bazel has done to make sure builds that depend upon `gson` are reproducible.
These lock files can be very verbose, but they provide a known, centralized definition for how dependencies relate to each other.

For now, we'll install Gson as a dependency into a Java binary by creating a new target in the `greeter` package:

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
    deps = [
        "//libraries/stdlib/python:strings",
    ],
    main = "hello.py",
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
)
```

Now we need to write the code to implement the `java_json` target, so let's create `HelloJson.java`:

```java
import libraries.stdlib.Strings;
import com.google.gson.Gson;
import java.util.HashMap;

public class HelloJson {
    public static void main(String args[]) {
        String concatedArgs = Strings.concatArray(args);
        String basis = "Hello, ";

        HashMap<String, String> greeting = new HashMap<>();
        greeting.put("greeting", basis.concat(concatedArgs));

        Gson gson = new Gson();
        String json = gson.toJson(greeting);

        System.out.println(json);
    }
}
```

Our new target should generate a JSON response as a greeting, so let's build and execute our target.
We've used the `run` command to generate our lock file, and we're building an executable target, so let's try directly running the target:

```sh
$ bazelisk run //greeter:java_json Nick
Starting local Bazel server (8.3.1) and connecting to it...
INFO: Analyzed target //greeter:java_json (96 packages loaded, 4343 targets configured).
INFO: Found 1 target...
Target //greeter:java_json up-to-date:
  bazel-bin/greeter/java_json
  bazel-bin/greeter/java_json.jar
INFO: Elapsed time: 9.688s, Critical Path: 1.97s
INFO: 23 processes: 4 action cache hit, 11 internal, 8 darwin-sandbox, 4 worker.
INFO: Build completed successfully, 23 total actions
INFO: Running command line: bazel-bin/greeter/java_json <args omitted>
{"greeting":"Hello, Nick"}
```

Now that we have running software, let's see what this target depends upon.
To do that, we'll use the `deps` function in our query.

```sh
bazelisk query "deps(//greeter:java_json)" --output=graph --nograph:factored > visualizations/src/java_json_dependencies_unfactored.gv
dot -Tpng < visualizations/src/java_json_dependencies_unfactored.gv > visualizations/out/java_json_dependencies_unfactored.png
```

Which produces:

![An extremely zoomed out target graph which shows all of the dependencies that implement the tooling in the maven toolchain](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/tags/v4/visualizations/out/java_json_dependencies_unfactored.png)

Why does this look so different than before?
Well, we've added a dependency from another repository `@maven` and Bazel is faithfully following the dependency chain used to implement `rules_jvm_external`.
While interesting, it doesn't explain the actual runtime dependencies of our target.
To see those, we'll instruct Bazel to ignore the dependencies generated from tooling:

```sh
bazelisk query "deps(//greeter:java_json)" --output=graph --notool_deps > visualizations/src/java_json_dependencies_no_tools_unfactored.gv
dot -Tpng < visualizations/src/java_json_dependencies_no_tools_unfactored.gv > visualizations/out/java_json_dependencies_no_tools_unfactored.png
```

![An target graph highlighting our dependency on Google Gson and its transitive dependencies](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/tags/v4/visualizations/out/java_json_dependencies_no_tools_unfactored.png)

This graph shows our dependency on Google Gson, as well as the runtime requirements that go into an executable binary with dependencies.
Our artifacts now contain a lot more information and nuance, and Bazel is reflecting that fact back to us.
Now we'll reinforce these concepts by installing a Python library:

### External Python Libraries

Python comes with an internal JSON library that we'll use to create an analogue to `HelloJson.java`, but we'll still install an external dependency for parity.
To manage python dependencies from `Pypi`, we'll need to install `pip` in MODULE.bazel.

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

## Rules to download dependencies from Maven Central
bazel_dep(
    name = "rules_jvm_external",
    version = "6.8"
)

## Aliases local uses of `maven` to the rules defined by `rules_jvm_external`
maven = use_extension("@rules_jvm_external//:extensions.bzl", "maven")

# Defines the dependencies and source repositories we'd like to install from
maven.install(
    # Makes rules_jvm_external aware of other Bazel modules locally, or in the source code of dependencies
    known_contributing_modules = ["bite-sized-bazel", "protobuf"],
    # The file where rules_jvm_external stores how transitive dependencies were resolved
    lock_file = "//:maven_install.json",
    # The artifacts we've installed from Maven central
    artifacts = [
        "com.google.code.gson:gson:2.13.2", # JSON Encoding
    ],
    # Installs the source JAR alongside the artifact JAR
    fetch_sources = True,
    # The list of Maven repositories and mirrors we'll download dependencies from
    # This will be inspected and attempted in a top-down order
    repositories = [
        "https://repo1.maven.org/maven2",
        "https://maven-central.storage-download.googleapis.com/maven2/"
    ],
)

# Make Bazel aware of the artifacts and targets from Maven
use_repo(maven, "maven")

## Rules to run Python code as a binary
bazel_dep(
    name = "rules_python",
    version = "1.6.1",
)

# Alias local uses of `pip` to the rules defined by `rules_jvm_external`
pip = use_extension("@rules_python//python/extensions:pip.bzl", "pip")

# Parse the requirements lockfile generated by the top-level BUILD file
pip.parse(
    download_only = True,
    hub_name = "pypi",
    python_version = "3.11",
    requirements_lock = "//:requirements_lock.txt",
)

# Make Bazel aware of the artifacts and targets from PIP
use_repo(pip, "pypi")
```

Unfortunately, as of writing, Python `3.13.x` has not hit a state of adoption where artifacts may be easily installed and compatible at that version.
As you can see above, we've downgraded to `3.11` for easier adoption, which is also reflected in `.python-version`:

```sh
3.11.9
```

We've also declared a `//:requirements_lock.txt` dependency we'll add to the root BUILD file.

```python
"""
Top-level repository files Bazel needs to access
"""
load("@rules_python//python:pip.bzl", "compile_pip_requirements")

# The file where rules_jvm_external stores how transitive dependencies were resolved
filegroup(
    name = "maven_install.json",
    srcs = [
        "maven_install.json",
    ],
    visibility = [
        "//visibility:public",
    ],
)

# The source requirements file from which the lockfile will be generated
compile_pip_requirements(
    name = "python_requirements",
    src = "requirements.in",
    requirements_txt = "requirements_lock.txt",
)
```

We also need to create `requirements.in` and `requirements_lock.txt` to store the dependencies we'd like to install and their locked versions.

```sh
touch requirements.in
touch requirements_lock.txt
echo "json-lineage==0.2.2" > requirements.in
```

This sets us up to download [`json-lineage`](https://pypi.org/project/json-lineage/) at version 0.2.2 and gives Bazel a location to write a lock file.
Now we'll run the Bazel command to download our dependencies:

```sh
bazelisk run //:python_requirements.update
```

This file is less verbose than the one generated by Maven, and contains similar warnings about directly editing its contents.
Let's update our `greeter` package to contain a `python_json` target:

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
    deps = [
        "//libraries/stdlib/python:strings",
    ],
    main = "hello.py",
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
)
```

We'll also need to write a `hellojson.py` file to execute:

```python
import libraries.stdlib.python.strings as str
import json
import sys

basis = "Hello, "
basis += str.concatArray(sys.argv[1:])

print(json.dumps({"greeting": basis}))
```

Which we can also run:

```sh
$ bazelisk run //greeter:python_json Nick
INFO: Analyzed target //greeter:python_json (84 packages loaded, 3495 targets configured).
INFO: Found 1 target...
Target //greeter:python_json up-to-date:
  bazel-bin/greeter/python_json
INFO: Elapsed time: 3.493s, Critical Path: 0.25s
INFO: 6 processes: 5 internal, 1 darwin-sandbox.
INFO: Build completed successfully, 6 total actions
INFO: Running command line: bazel-bin/greeter/python_json <args omitted>
{"greeting": "Hello, Nick"}
```

We can now see the full target graph of our target, including tool dependencies:

```sh
bazelisk query "deps(//greeter:python_json)" --output=graph --nograph:factored > visualizations/src/python_json_dependencies_unfactored.gv
dot -Tpng < visualizations/src/python_json_dependencies_unfactored.gv > visualizations/out/python_json_dependencies_unfactored.png
```

Which produces:

![An extremely zoomed out target graph which shows all of the dependencies that implement the tooling in the pypi toolchain](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/tags/v4/visualizations/out/python_json_dependencies_unfactored.png)

This is unsurprising, as Python requires a lot of functionality to implement a tool chain that we can use.
Let's see what it looks like with tooling removed:

```sh
bazelisk query "deps(//greeter:python_json)" --output=graph --notool_deps > visualizations/src/python_json_dependencies_no_tools_unfactored.gv
dot -Tpng < visualizations/src/python_json_dependencies_no_tools_unfactored.gv > visualizations/out/python_json_dependencies_no_tools_unfactored.png
```

Which produces:

![A target graph highlighting our dependency on json-lineage](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/tags/v4/visualizations/out/python_json_dependencies_no_tools_unfactored.png)

This also shows a dependency on `json-lineage`.
Take a moment and think to yourself, "Would I expect to see this dependency in the graph if it isn't imported in my Python project?"

On the one hand, it is declared as a dependency in a BUILD file.
On the other hand, there is nothing in the source code that loads the dependency at run time.
Ultimately, Bazel provides a declarative language for establishing dependencies between artifacts, and its tools faithfully record the information they are provided.
As we've seen in previous lessons, failing to provide the targets declared as dependencies will result in build-time failures.
Failing to declare dependencies on classes, packages, and libraries used in source code will lead to compilation or interpretation time failures, depending on the language's runtime.
In time, we'll learn about tools and techniques that verify these dependencies to help prevent mistakes.
Until then, we'll keep a careful eye on the dependencies we declare in BUILD files and in our code.

## Zooming Out

Now that we've built a few libraries, let's see what our repository's target graph looks like:

```sh
bazelisk query //... --output=graph --nograph:factored > visualizations/src/external_dependencies_unfactored.gv
dot -Tpng < visualizations/src/external_dependencies_unfactored.gv > visualizations/out/external_dependencies_unfactored.png
```

Which produces:

![An target graph of our project- displaying relationships between greeter targets and our libraries](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/tags/v4/visualizations/out/external_dependencies_unfactored.png)

We can now see that our `python` and `python_json` targets depend upon the Python standard library we've developing- and a similar picture for Java.
We now also have nodes that show the relationships in our lock files.
However, we do not see the tooling or external dependencies we did when we used the `deps` function in a query.
Because our query was scoped to the current repository (which is a shorthand reference to the one named `bite-sized-bazel` in MODULE.bazel), we only see targets that we've built and declared.

For now, we know how to declare dependencies on internal and external resources, query the dependencies of our targets, and run binaries with Bazel.
Next time, we'll explore another common Bazel command: `test`.

To compare your progress, you can view [these changes on GitHub](https://github.com/nnichols/bite-sized-bazel/tree/v4).

[Previous - Lesson 3: Building Artifacts](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-3:-Building-Artifacts)
|
[Next - Lesson 5: Executing Tests](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-5:-Executing-Tests)

## Further Reading

- [Bazel Query Guide](https://bazel.build/query/guide)
- [Java Bazel Rules](https://bazel.build/reference/be/java)
- [Python Bazel Rules](https://bazel.build/reference/be/python)
- [External Maven Rules](https://github.com/bazel-contrib/rules_jvm_external?tab=readme-ov-file)
- [Google Gson](https://github.com/google/gson)
- [json-lineage](https://github.com/Salaah01/json-lineage)
