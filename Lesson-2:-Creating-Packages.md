# Creating Packages

The primary unit of organization in Bazel is called a [**package**.](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#package)
Packages are used to group multiple, related [**targets**](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#target) together.

For example, a package defining a web service may define the following targets:

- An executable that launches the web server
- An integration test suite
- A unit test suite
- A Docker image that contains the web server executable

Each of these targets will be assigned a [**label**](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#label) which combines the name of the package with the name of the target.
For example:

- `//my_service:executable`
- `//my_service:integration_tests`
- `//my_service:unit_tests`
- `//my_service:image`

All labels have a structure of `// { package name } : { target name }`.
To see all of the labels in our project, we'll run a [query](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#query-command) with Bazel.

```sh
$ bazelisk query //...
INFO: Empty results
```

Right now, we don't have any packages defined.
Let's fix that.

## Creating A Package

Packages are any subdirectory which contain a `BUILD` file and all of their subdirectories, except for those which contain their own `BUILD` file.
Let's create a `hello_world` package to learn more:

```sh
mkdir hello_world
touch hello_world/BUILD
```

Let's edit our [BUILD](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#build-file) file to define a single target.
To begin, we'll use a built-in **rule** which creates a target that groups files together.
BUILD files are written in a language called Starlark, which is a dialect of Python that Bazel uses for configuration.

```python
"""
This is an example build file which creates a named target for a single file
"""

filegroup(
    name = "demo",
    srcs = ["hello_world.md"]
)
```

The `filegroup` rule we're using above will create a target named `demo` in the `hello_world` package that is a reference to a single file named `hello_world.md`.
That file doesn't exist yet, so lets create it:

```sh
touch hello_world/hello_world.md
```

Let's also give it some content

```markdown
# Hello World

I am but a humble hello world file.
```

Now that we have a package containing a target, let's see what labels Bazel can query for:

```sh
$ bazelisk query //...
//hello_world:demo
```

Now that we've created our first package, let's develop some muscle memory by creating a second one.

### The Second Pass

Previously, we learned that packages are any subdirectory which contain a `BUILD` file and all of their subdirectories, except for those which contain their own `BUILD` file.
Let's see what that means in practice by creating an `inner_world` subdirectory to `hello_world` and defining a package therein.

```sh
mkdir hello_world/inner_world
touch hello_world/inner_world/BUILD
touch hello_world/inner_world/a_file.md
touch hello_world/inner_world/another_file.md
```

Let's start by updating out markdown files.
For `hello_world/inner_world/a_file.md`:

```markdown
# A File

I belong to the inner world.
```

And for `hello_world/inner_world/another_file.md`:

```markdown
# Another File

Just another file in the inner world.
```

Now, let's define a `filegroup` in our BUILD file that contains both of these.
Using what we saw before, we could write:

```python
"""
This is an example build file which creates a named target for a single file
"""

filegroup(
    name = "documentation",
    srcs = [
        "a_file.md",
        "another_file.md",
    ],
)
```

And Bazel confirms this works:

```sh
$ bazelisk query //...
//hello_world:demo
//hello_world/inner_world:documentation
```

However, we'd have to remember to update the `srcs` argument every time we wrote new documentation.
To solve that type of problem, we'll use the built-in Bazel `glob` function:

```python
"""
This is an example build file which creates a named target for multiple files.
"""

filegroup(
    name = "documentation",
    srcs = glob(
        ["*.md"]
    ),
)
```

This will automatically group files with a `.md` suffix.
And Bazel confirms this works:

```sh
$ bazelisk query //...
//hello_world:demo
//hello_world/inner_world:documentation
```

As we can see in the above output, we have two labels from two distinct packages.
Because `hello_world/inner_world` has its own BUILD file, it does not belong to the `hello_world` package.
This gives us fine-grained control over packages and all of the functionality they bundle together.
Ultimately, this gives us control over the dependency relationships between the packages and targets we define.

## The Target Graph

To understand Bazel's dependency management, let's create a third package.
This package will declare a dependency on the two targets we've defined above.

```sh
mkdir collector
touch collector/BUILD
touch collector/my_file.md
```

We'll fill in `collector/my_file.md` with the following:

```markdown
# My File

A file that only exists in collector.
```

Now, we'll create our BUILD file:

```python
"""
This is an example build file which depends on other packages
"""

filegroup(
    name = "demo",
    srcs = [
        "my_file.md",
        "//hello_world:demo",
        "//hello_world/inner_world:documentation",
    ],
)
```

In this build file, we're using the labels we previously saw from our query to declare a dependency from `//collector:demo` to `"//hello_world:demo"` and `"//hello_world/inner_world:documentation"`

We can now execute a query to see our new target:

```sh
$ bazelisk query //...
//collector:demo
//hello_world:demo
//hello_world/inner_world:documentation
```

It exists, but that doesn't tell us much about the relationships between everything we've made.
Let's write a query that can help us visualize them:

```sh
$ bazelisk query '//...' --output graph
digraph mygraph {
  node [shape=box];
  "//collector:demo"
  "//collector:demo" -> "//hello_world:demo\n//hello_world/inner_world:documentation"
  "//hello_world:demo\n//hello_world/inner_world:documentation"
}
```

The output can be a little difficult to read, but this format is compatible with [graphviz](https://graphviz.org/) which we can use to generate a `.png`

```sh
mkdir visualizations
mkdir visualizations/src
mkdir visualizations/out
bazelisk query '//...' --output graph > visualizations/src/filegroup_deps.gv
dot -Tpng < visualizations/src/filegroup_deps.gv  > visualizations/out/filegroup_deps.png
```

[![A graph relationship showing a dependency from the collector package to our other packages](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/filegroup_deps.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/filegroup_deps.png)

We can see the directional relationship from `//collector:demo` to `"//hello_world:demo"` and `"//hello_world/inner_world:documentation"`.
The relationships between all of our targets is stored in a [target graph.](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#target-graph)
However, the default output has grouped our. two direct dependencies together to save some space.
If you'd like to see an ungrouped version of the output we can pass an additional flag `--nograph:factored`.

```sh
bazelisk query '//...' --output graph --nograph:factored > visualizations/src/filegroup_deps_unfactored.gv
dot -Tpng < visualizations/src/filegroup_deps_unfactored.gv  > visualizations/out/filegroup_deps_unfactored.png
```

[![A graph relationship showing a dependency from the collector package to our other packages with different formatting](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/filegroup_deps_unfactored.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/filegroup_deps_unfactored.png)

This relationship graph is a core feature of Bazel.
Bazel can use this graph to understand the order in which it needs to work build dependencies, and when it can re-use information from earlier executions.
We'll learn more about that later, but these queries and visualization tools will be useful as our target graph grows more and more complex.

To compare your progress, you can view [these changes on GitHub](https://github.com/nnichols/bite-sized-bazel/tree/v2).

[Previous - Lesson 1: Installing Bazel](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-1:-Installing-Bazel)
|
[Next - Lesson 3: Building Artifacts](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-3:-Building-Artifacts)

## Further Reading

- [General Bazel Rules](https://bazel.build/reference/be/general)
- [General Bazel Functions](https://bazel.build/reference/be/functions)
- [graphviz](https://graphviz.org/)
- [Bazel Query Reference](https://bazel.build/query/language)
