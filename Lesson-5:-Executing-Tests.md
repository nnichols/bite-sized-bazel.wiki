# Testing

At this stage, we've built a few libraries and used them as dependencies across packages.
The confidence that our code works has only been grounded in actually running it so far, so let's write some tests.
We'll start by writing some tests for our Python string library.

## Python Testing

Python ships with its own unit testing functionality, which we'll leverage to test our string library.
Let's create a file to house our tests now:

```sh
touch libraries/stdlib/python/strings_test.py
```

Depending on the programming languages you've used in the past, it may either seem natural or bizarre to group production code and test code side-by-side.
Remember, Bazel gives us the power to choose a file organization scheme that best fits our needs.
The BUILD files we author, and the targets they contain, give us the power to cherry-pick the files we want and to develop the organization conventions we want to use.

Now that we have a test file, we'll use the `unittest` library to test the `concatArray` method:

```python
import unittest
import libraries.stdlib.python.strings as str

class TestStringMethods(unittest.TestCase):

    def test_concatArrayEmpty(self):
        self.assertEqual(str.concatArray([]), '')

    def test_concatArrayOneEntry(self):
        self.assertEqual(str.concatArray(['hello']), 'hello')

    def test_concatArraySeveralEntries(self):
        self.assertEqual(str.concatArray(['hello' ' testing']), 'hello testing')

# Execute the tests defined in the above class
if __name__ == '__main__':
    unittest.main()
```

These tests confirm the behavior of `concatArray` in three scenarios:

- Our code receives an empty array
- Our code receives an array with exactly one element
- Our code receives an array with several elements

Now that we have some tests, let's execute them.
Luckily, `rules_python` comes with a `py_test` rule to define a runnable test suite.
Let's update `libraries/stdlib/python/BUILD`:

```python
"""
Builds consumable libraries.
"""
load("@rules_python//python:defs.bzl", "py_library", "py_test")

package(default_visibility = ["//visibility:public"])

py_library(
    name = "strings",
    srcs = ["strings.py"],
)

py_test(
    name = "strings_test",
    size = "small",
    deps = [":strings"],
    srcs = ["strings_test.py"]
)
```

This above updates the BUILD to load the `py_test` target.
We then use that rule to define a target `strings_test`, which depends upon the `concatArray` method we authored in the `:strings` target in the same package, and the test source code is located in our `strings_test.py` file.
Additionally, we can see a new parameter `size`.

Bazel uses the `size` parameter with testing targets to determine the appropriate timeout thresholds for testable targets and to help predict the amount of CPU and RAM required to execute those tests.
This parameter, and a few others, are part of a collection of attributes common to all [targets used to define tests.](https://bazel.build/reference/be/common-definitions#common-attributes-tests)

Additionally, this is our first time seeing `:strings` as a pattern used to refer to a specific label.
In the same way that we only have to use prefixes like `@maven` when we need to build targets outside of our core repository, we also only need to use the leading package identifier, in this case `//libraries/stdlib/python`, when we refer to targets outside of our current package.
Therefor, the `:strings` we see above is equivalent to both `//libraries/stdlib/python:strings` and `@bite-sized-bazel//libraries/stdlib/python:strings`.

Now we've defined the test target.
Previously, we've used `query`, `build`, and `run` with the Bazel CLI, and now we'll start using `test`.
To run the unit tests we've just written, execute the [test command](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#test-command):

```sh
$ bazelisk test //libraries/stdlib/python:strings_test
INFO: Analyzed target //libraries/stdlib/python:strings_test (80 packages loaded, 3491 targets configured).
INFO: Found 1 test target...
Target //libraries/stdlib/python:strings_test up-to-date:
  bazel-bin/libraries/stdlib/python/strings_test
INFO: Elapsed time: 13.968s, Critical Path: 0.92s
INFO: 2 processes: 4 action cache hit, 2 darwin-sandbox.
INFO: Build completed successfully, 2 total actions
//libraries/stdlib/python:strings_test                                   PASSED in 0.6s

Executed 1 out of 1 test: 1 test passes.
```

Great!
All of our tests pass- but why do we see `Executed 1 out of 1 test: 1 test passes.`?
Take a moment to ask yourself "How many tests would I expect Bazel to report here?"

Bazel primarily operates on the primitives we define in BUILD files.
Since we have one testable target, Bazel is treating that as a single, atomic unit.
To see how the Python unit testing utilities would treat this target, we'll look at the artifact Bazel built to represent our test run.

In [Lesson 1](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-1:-Installing-Bazel), we briefly addressed a symlink directory named `bazel-testlogs` which had appeared in our repository.
Let's open it up, and find the tests results from our Python suite:

```sh
$ ls bazel-testlogs/libraries/stdlib/python/strings_test
test.cache_status     test.log              test.outputs          test.outputs_manifest test.raw_splitlogs    test.xml
```

Under the hood, jUnit XML files are used to keep track of the output and status of test execution. These are written by the test runner and collected by Bazel.
We can see what Python's unit testing library would have written to stdout by reading the relevant XML file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuites>
  <testsuite name="libraries/stdlib/python/strings_test" tests="1" failures="0" errors="0">
    <testcase name="libraries/stdlib/python/strings_test" status="run" duration="0" time="0"></testcase>
      <system-out>
Generated test.log (if the file is not UTF-8, then this may be unreadable):
<![CDATA[exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //libraries/stdlib/python:strings_test
-----------------------------------------------------------------------------
...
----------------------------------------------------------------------
Ran 3 tests in 0.000s

OK]]>
      </system-out>
    </testsuite>
</testsuites>
```

Here we see that the three test cases we authored are accounted for.
Now let's see what the output would look like if our tests had failed.
To do that, let's break the assertion in `test_concatArrayOneEntry`:

```python
def test_concatArrayOneEntry(self):
    self.assertEqual(str.concatArray(['hello']), 'goodbye')
```

And re-execute our tests:

```sh
$ bazelisk test //libraries/stdlib/python:strings_test
INFO: Analyzed target //libraries/stdlib/python:strings_test (0 packages loaded, 0 targets configured).
FAIL: //libraries/stdlib/python:strings_test (Exit 1) (see bazel-out/darwin_arm64-fastbuild/testlogs/libraries/stdlib/python/strings_test/test.log)
INFO: Found 1 test target...
Target //libraries/stdlib/python:strings_test up-to-date:
  bazel-bin/libraries/stdlib/python/strings_test
INFO: Elapsed time: 0.690s, Critical Path: 0.58s
INFO: 2 processes: 2 darwin-sandbox.
INFO: Build completed, 1 test FAILED, 2 total actions
//libraries/stdlib/python:strings_test                                   FAILED in 0.5s
  bazel-out/darwin_arm64-fastbuild/testlogs/libraries/stdlib/python/strings_test/test.log

Executed 1 out of 1 test: 1 fails locally.
```

We can open the resulting jUnit XML file to see what exactly broke:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuites>
  <testsuite name="libraries/stdlib/python/strings_test" tests="1" failures="0" errors="1">
    <testcase name="libraries/stdlib/python/strings_test" status="run" duration="0" time="0"><error message="exited with error code 1"></error></testcase>
      <system-out>
Generated test.log (if the file is not UTF-8, then this may be unreadable):
<![CDATA[exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //libraries/stdlib/python:strings_test
-----------------------------------------------------------------------------
.F.
======================================================================
FAIL: test_concatArrayOneEntry (__main__.TestStringMethods.test_concatArrayOneEntry)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "bazel-out/darwin_arm64-fastbuild/bin/libraries/stdlib/python/strings_test.runfiles/_main/libraries/stdlib/python/strings_test.py", line 10, in test_concatArrayOneEntry
    self.assertEqual(str.concatArray(['hello']), 'goodbye')
AssertionError: 'hello' != 'goodbye'
- hello
+ goodbye


----------------------------------------------------------------------
Ran 3 tests in 0.000s

FAILED (failures=1)]]>
      </system-out>
    </testsuite>
</testsuites>
```

Naturally, navigating to the underlying jUnit XML files every time we hit a test failure could be frustrating.
For that reason, the `test` command has a flag `test_output` that we can use to send this information back to the terminal.

```sh
$ bazelisk test //libraries/stdlib/python:strings_test --test_output=streamed
WARNING: Streamed test output requested. All tests will be run locally, without sharding, one at a time
INFO: Analyzed target //libraries/stdlib/python:strings_test (0 packages loaded, 4 targets configured).
.F.
======================================================================
FAIL: test_concatArrayOneEntry (__main__.TestStringMethods.test_concatArrayOneEntry)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "bazel-out/darwin_arm64-fastbuild/bin/libraries/stdlib/python/strings_test.runfiles/_main/libraries/stdlib/python/strings_test.py", line 10, in test_concatArrayOneEntry
    self.assertEqual(str.concatArray(['hello']), 'goodbye')
AssertionError: 'hello' != 'goodbye'
- hello
+ goodbye


----------------------------------------------------------------------
Ran 3 tests in 0.000s

FAILED (failures=1)
FAIL: //libraries/stdlib/python:strings_test (Exit 1) (see bazel-out/darwin_arm64-fastbuild/testlogs/libraries/stdlib/python/strings_test/test.log)
INFO: Found 1 test target...
Target //libraries/stdlib/python:strings_test up-to-date:
  bazel-bin/libraries/stdlib/python/strings_test
INFO: Elapsed time: 0.742s, Critical Path: 0.59s
INFO: 2 processes: 5 action cache hit, 2 darwin-sandbox.
INFO: Build completed, 1 test FAILED, 2 total actions
//libraries/stdlib/python:strings_test                                   FAILED in 0.5s
  bazel-out/darwin_arm64-fastbuild/testlogs/libraries/stdlib/python/strings_test/test.log

Executed 1 out of 1 test: 1 fails locally.
```

Before continuing, be sure to fix the tests back to their original state.

## Java Testing

Unlike Python, Java does not ship with its own unit testing classes baked in.
Since Bazel's testing uses jUnit as a common format for communication, we'll follow that convention.
In your own uses of Bazel, you can pick the testing library that works best for you.
To begin, we need to update the call to `maven.install` in our `MODULE.bazel` file to declare a dependency on the jUnit library:

```python
# Defines the dependencies and source repositories we'd like to install from
maven.install(
    # Makes rules_jvm_external aware of other Bazel modules locally, or in the source code of dependencies
    known_contributing_modules = ["bite-sized-bazel", "protobuf"],
    # The file where rules_jvm_external stores how transitive dependencies were resolved
    lock_file = "//:maven_install.json",
    # The artifacts we've installed from Maven central
    artifacts = [
        "com.google.code.gson:gson:2.13.2", # JSON Encoding
        "junit:junit:4.13.2", # Java Testing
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
```

Then we'll need to rebuild the lock file used to manage dependencies:

```sh
$ REPIN=1 bazelisk run @maven//:pin
INFO: Analyzed target @@rules_jvm_external++maven+maven//:pin (3 packages loaded, 7 targets configured).
INFO: Found 1 target...
Target @@rules_jvm_external++maven+unpinned_maven//:pin up-to-date:
  bazel-bin/external/rules_jvm_external++maven+unpinned_maven/pin
INFO: Elapsed time: 0.188s, Critical Path: 0.00s
INFO: 1 process: 5 action cache hit, 1 internal.
INFO: Build completed successfully, 1 total action
INFO: Running command line: bazel-bin/external/rules_jvm_external++maven+unpinned_maven/pin rules_jvm_external++maven+unpinned_maven/unsorted_deps.json
Successfully pinned resolved artifacts for @maven, ~/bite-sized-bazel/maven_install.json is now up-to-date.
```

However, you may notice that the lock file has not changed.
Take a moment to ask yourself, "Under what conditions would I expect a lock file to remain unchanged while installing a dependency?"

Bazel pinned all of the transitive dependencies of Google's Gson during our last lesson, and we can see that jUnit was one of those dependencies across `maven_install.json` in blocks like these:

```json
"com.google.guava:guava-testlib": [
      "com.google.code.findbugs:jsr305",
      "com.google.errorprone:error_prone_annotations",
      "com.google.guava:guava",
      "com.google.j2objc:j2objc-annotations",
      "junit:junit",
      "org.checkerframework:checker-qual"
    ],
```

Since we declared a dependency on the same version of jUnit as Gson, there's no further work to do.

Now that we have jUnit available, let's write a `StringsTest` class to test the `concatArray` method we wrote in Java:

```sh
touch libraries/stdlib/java/StringsTest.java
```

And write similar assertions to those we wrote in Python:

```java
package libraries.stdlib;

import libraries.stdlib.Strings;
import org.junit.Test;

import static org.junit.Assert.assertEquals;

public class StringsTest {

    @Test
    public void concatArrayEmptyTest(){
        String[] in = new String[0];
        String expected = "";
        String actual = Strings.concatArray(in);
        assertEquals(expected, actual);
    }

    @Test
    public void concatArraySingleEntryTest() {
        String[] in = {"hello"};
        String expected = "hello";
        String actual = Strings.concatArray(in);
        assertEquals(expected, actual);
    }

    @Test
    public void concatArraySeveralEntriesTest() {
        String[] in = { "hello", " testing" };
        String expected = "hello testing";
        String actual = Strings.concatArray(in);
        assertEquals(expected, actual);
    }

}
```

Now that our test class exists, we'll need to wire it up to the `java_test` rule in `rules_java`.
For Java testing in Bazel, it's normal to pre-bundle test classes into their own jars.
That said, we can use the `testonly` argument of `java_library` to signal to Bazel that these artifacts should only ever be loaded into testable targets.

Here's what our BUILD file looks like now:

```python
"""
Builds consumable libraries of static methods.
"""
load("@rules_java//java:defs.bzl", "java_library", "java_test")

package(default_visibility = ["//visibility:public"])

java_library(
    name = "strings",
    srcs = ["Strings.java"]
)

java_library(
    name = "string_test_class",
    deps = [
        ":strings",
        "@maven//:junit_junit"
    ],
    testonly = True,
    srcs = ["StringsTest.java"],
)

java_test(
    name = "strings_test",
    size = "small",
    runtime_deps = [
        ":strings",
        ":string_test_class",
        "@maven//:junit_junit",
    ],
    test_class = "libraries.stdlib.StringsTest"
)
```

We'll execute these tests the same way we did with those written in Python:

```sh
$ bazelisk test //libraries/stdlib/java:strings_test

INFO: Analyzed target //libraries/stdlib/java:strings_test (95 packages loaded, 4366 targets configured).
INFO: Found 1 test target...
Target //libraries/stdlib/java:strings_test up-to-date:
  bazel-bin/libraries/stdlib/java/strings_test
  bazel-bin/libraries/stdlib/java/strings_test.jar
INFO: Elapsed time: 8.929s, Critical Path: 1.21s
INFO: 3 processes: 28 action cache hit, 1 internal, 1 darwin-sandbox, 1 worker.
INFO: Build completed successfully, 3 total actions
//libraries/stdlib/java:strings_test                                     PASSED in 0.5s

Executed 1 out of 1 test: 1 test passes.
```

Like before, we can see the results written to the `bazel-testlogs`:

```sh
$ ls bazel-testlogs/libraries/stdlib/java/strings_test
test.cache_status     test.log              test.outputs          test.outputs_manifest test.raw_splitlogs    test.xml
```

Since our tests are built on top of jUnit, the resulting XML contains a bit more information:

```xml
<?xml version='1.0' encoding='UTF-8'?>
<testsuites>
  <testsuite name='libraries.stdlib.StringsTest' timestamp='2025-10-01T21:31:13.285Z' hostname='localhost' tests='3' failures='0' errors='0' time='0.002' package='' id='0'>
    <properties />
    <testcase name='concatArrayEmptyTest' classname='libraries.stdlib.StringsTest' time='0.002' />
    <testcase name='concatArraySingleEntryTest' classname='libraries.stdlib.StringsTest' time='0.0' />
    <testcase name='concatArraySeveralEntriesTest' classname='libraries.stdlib.StringsTest' time='0.0' />
    <system-out />
    <system-err /></testsuite></testsuites>
```

## Zooming Out

In the above lesson, we saw that the `test` command can be used to execute tests the same way `run` was used to execute the binaries we built.
So, how do we know what targets can be executed with `test`?
When we encounter questions like that, we'll use Bazel's introspection tool: `query`.
The query command supports a function to filter for tests:

```sh
$ bazelisk query "tests(//...)"
//:python_requirements.test
//libraries/stdlib/java:strings_test
//libraries/stdlib/python:strings_test
```

We can see the two test targets we built, as well as a `//:python_requirements.test` target that entered the graph during the last lesson.
Now that we have experience running the test command, let's try testing `//:python_requirements.test`.

```sh
$ bazelisk test //:python_requirements.test
INFO: Analyzed target //:python_requirements.test (15 packages loaded, 1243 targets configured).
INFO: Found 1 test target...
Target //:python_requirements.test up-to-date:
  bazel-bin/python_requirements.test
INFO: Elapsed time: 4.775s, Critical Path: 4.01s
INFO: 6 processes: 4 internal, 2 local.
INFO: Build completed successfully, 6 total actions
//:python_requirements.test                                              PASSED in 3.5s

Executed 1 out of 1 test: 1 test passes.
```

If we check the test logs, we'll see that it echoes out the content of our Python lock file.
Many rulesets and toolchains embed targets like these as a mechanism to sanity check their own functionality.
Bazel does not give these targets special treatment, nor does it hide them from us- it faithfully records and reports them the same way it would record and report results for our own tests.

To end, let's see how our new test targets have changed the dependency tree.
We'll start with Python:

```sh
bazelisk query "deps(//libraries/stdlib/python:strings_test)" --output=graph --notool_deps --nograph:factored > visualizations/src/python_test_deps_unfactored.gv
dot -Tpng < visualizations/src/python_test_deps_unfactored.gv > visualizations/out/python_test_deps_unfactored.png
```

Which produces:

[![An target graph of the python tests we wrote- including their dependency on the library they test](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/python_test_deps_unfactored.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/python_test_deps_unfactored.png)

Most importantly, we see the dependency chain from our tests to the source code they put under test.
We can see the same on the Java side too:

```sh
bazelisk query "deps(//libraries/stdlib/java:strings_test)" --output=graph --notool_deps --nograph:factored > visualizations/src/java_test_deps_unfactored.gv
dot -Tpng < visualizations/src/java_test_deps_unfactored.gv > visualizations/out/java_test_deps_unfactored.png
```

Which produces:

[![An target graph of the Java tests we wrote- including their dependency on the library they test](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/java_test_deps_unfactored.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/java_test_deps_unfactored.png)

Finally, let's look at the overall state of the targets we've defined

```sh
bazelisk query //... --output=graph --notool_deps --nograph:factored > visualizations/src/unfactored_basic_test_targets.gv
dot -Tpng < visualizations/src/unfactored_basic_test_targets.gv > visualizations/out/unfactored_basic_test_targets.png
```

Which produces:

[![The overall graph of our repository- showing new links between the Python and Java tests to the source code they put under test](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/unfactored_basic_test_targets.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/unfactored_basic_test_targets.png)

The three new targets we've authored (`//libraries/stdlib/python:strings_test`, `//libraries/stdlib/java:strings_test`, and `//libraries/stdlib/java:string_test_class`) now appear- and highlight their dependency upon the source code that they put under test.
We can follow the arrows in the graph to understand where our code is depended upon.
This gives us a great, graphical representation of how much of our code could be affected by the changes we make at any given time.
Additionally, Bazel uses this information to understand the sequencing of what needs to be built in order to fulfill our commands.
We'll learn more about that and the incremental steps Bazel takes later.

For now, we know how to write unit tests, run our test suites, and analyze their results using `py_test` and `java_test`.
Next time, we'll explore several of the rules that Bazel itself provides.

To compare your progress, you can view [these changes on GitHub](https://github.com/nnichols/bite-sized-bazel/tree/v5).

[Previous - Lesson 4: Dependency Management](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-4:-Dependency-Management)
|
[Next - Lesson 6: General Rules](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-6:-General-Rules)

## Further Reading

- [Bazel Test Execution Command](https://bazel.build/docs/user-manual#running-tests)
- [Common Attributes For Bazel Tests](https://bazel.build/reference/be/common-definitions#common-attributes-tests)
- [Java Bazel Rules](https://bazel.build/reference/be/java)
- [Python Bazel Rules](https://bazel.build/reference/be/python)
- [Python Unit Testing](https://docs.python.org/3/library/unittest.html)
- [jUnit Unit Testing](https://junit.org/junit4/)
