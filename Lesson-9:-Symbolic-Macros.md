# Symbolic Macros

In [Lesson 8,](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-8:-Build-Tools) we learned how to programmatically access and manipulate the content of `BUILD` files with `buildozer`.
While completing that lesson, you may have thought to yourself, "Why do I want a separate tool for this? Can I programmatically define BUILD files with Starlark?"
[Lesson 7](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-7:-Authoring-Rules) taught us how we can define new rules that generate a single rule target when used.
Today, we'll learn about symbolic macros, which can be used to generate multiple rule targets at once.

## Motivation

Over the course of the lessons, we've been using `bazel query` and `graphviz` to generate `.png` representations of the target graph.
For example:

```sh
bazelisk query "//..." --output=graph --nograph:factored > visualizations/src/build_tools_graph_unfactored.gv
dot -Tpng < visualizations/src/build_tools_graph_unfactored.gv > visualizations/out/build_tools_graph_unfactored.png
```

With tools like `make`, we'd create a target to eventually automate pieces of this process.
Using what we've learned so far, let's try to do the same with Bazel.
First, we'll create a new package for this lesson:

```sh
mkdir macros
touch macros/BUILD
```

We'll also copy over one of the `.gv` files we generated in the past to test with:

```sh
cp visualizations/src/basic_build_unfactored.gv macros/basic_build_unfactored.gv
```

Thinking back to [Lesson 6,](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-6:-General-Rules) we should be able to use `exports_files` and `genrule` to automate calling `dot`.

```python
exports_files(
    srcs = [
        "basic_build_unfactored.gv"
    ],
)

genrule(
    name = "basic_build_png",
    srcs = [
        "basic_build_unfactored.gv",
    ],
    outs = ["basic_build_png.png"],
    cmd = "dot -Tpng < $(locations :basic_build_unfactored.gv) > $@ ",
)
```

And now we have a buildable target to generate an image:

```sh
$ bazelisk build //macros:basic_build_png
Starting local Bazel server (8.3.1) and connecting to it...
INFO: Analyzed target //macros:basic_build_png (6 packages loaded, 9 targets configured).
INFO: Found 1 target...
Target //macros:basic_build_png up-to-date:
  bazel-bin/macros/basic_build_png.png
INFO: Elapsed time: 6.978s, Critical Path: 0.02s
INFO: 1 process: 1 action cache hit, 1 internal.
INFO: Build completed successfully, 1 total action
```

And if we open `bazel-bin/macros/basic_build_png.png`, we'll see the `.png` we generated back in [Lesson 3.](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-3:-Building-Artifacts)

[![A graph relationship showing a dependency from the collector package to the hello world and hello world inner world packages. There are now two new targets to represent the Python and Java greeters, which are connected to nothing](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/basic_build_unfactored.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/basic_build_unfactored.png)

Now, let's do it again:

```sh
cp visualizations/src/filegroup_deps.gv macros/filegroup_deps.gv
```

We'll now update `macros/BUILD` to add another `genrule`:

```python
exports_files(
    srcs = [
        "basic_build_unfactored.gv",
        "filegroup_deps.gv",
    ],
)

genrule(
    name = "basic_build_png",
    srcs = [
        "basic_build_unfactored.gv",
    ],
    outs = ["basic_build_png.png"],
    cmd = "dot -Tpng < $(locations :basic_build_unfactored.gv) > $@ ",
)

genrule(
    name = "filegroup_png",
    srcs = [
        "filegroup_deps.gv",
    ],
    outs = ["filegroup_png.png"],
    cmd = "dot -Tpng < $(locations :filegroup_deps.gv) > $@ ",
)
```

We'll also build this target:

```sh
$ bazelisk build //macros:filegroup_png
Starting local Bazel server (8.3.1) and connecting to it...
INFO: Analyzed target //macros:filegroup_png (6 packages loaded, 9 targets configured).
INFO: Found 1 target...
Target //macros:filegroup_png up-to-date:
  bazel-bin/macros/filegroup_png.png
INFO: Elapsed time: 7.042s, Critical Path: 0.01s
INFO: 1 process: 1 action cache hit, 1 internal.
INFO: Build completed successfully, 1 total action
```

And if we open `bazel-bin/macros/filegroup_png.png`, we'll see the `.png` we generated back in [Lesson 2.](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-2:-Creating-Packages)

[![A graph relationship showing a dependency from the collector package to our other packages](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/filegroup_deps.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/filegroup_deps.png)

At this point, we could continue the process of writing individual `genrule` targets for each of the fourteen `.gv` files we've made so far.
This is not only verbose, but the invocations are very repetitive- we have to match the `srcs` attribute to the location we're expanding in the `cmd`.

### A Quick Aside

While writing the above rule, a thought may have occurred to you, "Can I write the `.png` to `visualizations/out` directly? Can my `genrule` also run `cp` to move the file for me?"

This is one of the core philosophical differences between Bazel and other build tools you may have used in the past- modifying the current workspace or module as a side-effect of evaluating rules is actively discouraged.
One of Bazel's core principles is that builds must be reproducible.
Modifying the current workspace or module as a side-effect would violate that principle, because each invocation of `bazel build` or `bazel test` would modify the source tree, causing future instances of Bazel commands to produce _different_ results.
Violations like these, or embedding current timestamps/dates into build artifacts, limit how reproducible, and by extension how correct, our builds are.
Bazel's philosophy prefers solutions with the following properties in this order:

- **Correctness**: Builds must be correct.
  For a given source tree, the output of the same build should always be the same, regardless of what the output tree looks like.
- **Throughput**: The build system must strive to consistently produce consumable results, especially when utilizing shared computational resources.
- **Ease of Use**: When multiple implementations are equally correct and have similar throughput profiles, prefer the solution that is easier to use.
- **Latency**: All other things being equal, prefer the solution that arrives at output earlier.

Ultimately, users should always be able to run `bazel build //...` and `bazel test //...` without any previous invocations or local state present, without needing multiple invocations or manual intervention.
Developers and repositories may choose to adopt other tools and scripts which do modify the source tree, but they are considered to be outside  of Bazel's scope- for example, `buildozer`.

## Symbolic Macros for Rules

To simplify the `genrule`, we'll write a macro.
Macros, like rules, are defined in `.bzl` files:

```sh
touch macros/graphviz.bzl
```

Macros are defined with the `macro` function, which, like rules, assumes that the implementation will occur in a separate Starlark method:

```python
"""
A symbolic macro which processes a `.gv` file into a png.
"""

def _graphviz_impl(name, visibility, src, **kwargs):
    native.genrule(
        name = name,
        visibility = visibility,
        srcs = [src],
        outs = [name + ".png"],
        cmd = "dot -Tpng $< > $@ ",
        **kwargs
    )

# Macro declaration
graphviz = macro(
    doc = """Create a .png from the source .gv file

    The generated file name will share the same name as the input, but will have a different extension.
    """,
    implementation = _graphviz_impl,
    attrs = {
        "src": attr.label(
            doc = "Graph Files",
            allow_single_file = True,
            configurable = False,
        ),
        "srcs": None,
        "cmd": None,
        "outs": None,
    },
)
```

This builds a macro which inturn uses the same `genrule` we did previously, to generate a `.png` of a graphviz file.
Let's see what the invocation looks like in our `macros/BUILD` file:

```python
"""
Example usage of our custom macros.
"""

load(":graphviz.bzl", "graphviz")

exports_files(
    srcs = [
        "basic_build_unfactored.gv",
        "filegroup_deps.gv",
    ],
)

genrule(
    name = "basic_build_png",
    srcs = [
        "basic_build_unfactored.gv",
    ],
    outs = ["basic_build_png.png"],
    cmd = "dot -Tpng < $(locations :basic_build_unfactored.gv) > $@ ",
)

genrule(
    name = "filegroup_png",
    srcs = [
        "filegroup_deps.gv",
    ],
    outs = ["filegroup_png.png"],
    cmd = "dot -Tpng < $(locations :filegroup_deps.gv) > $@ ",
)

graphviz(
    name = "basic_build_unfactored",
    src = "basic_build_unfactored.gv",
)

graphviz(
    name = "filegroup_deps",
    src = "filegroup_deps.gv",
)
```

The macros are called the same way that `rules` would be.
Let's build them!

```sh
$ bazelisk build //macros:basic_build_unfactored
INFO: Analyzed target //macros:basic_build_unfactored (6 packages loaded, 9 targets configured).
INFO: Found 1 target...
Target //macros:basic_build_unfactored up-to-date:
  bazel-bin/macros/basic_build_unfactored.png
INFO: Elapsed time: 7.102s, Critical Path: 0.02s
INFO: 1 process: 1 action cache hit, 1 internal.
INFO: Build completed successfully, 1 total action

$ bazelisk build //macros:filegroup_deps
INFO: Analyzed target //macros:filegroup_deps (0 packages loaded, 2 targets configured).
INFO: Found 1 target...
Target //macros:filegroup_deps up-to-date:
  bazel-bin/macros/filegroup_deps.png
INFO: Elapsed time: 0.122s, Critical Path: 0.00s
INFO: 1 process: 1 action cache hit, 1 internal.
INFO: Build completed successfully, 1 total action
```

This simplifies the multiple invocations of `genrule` that we had relied upon previously.
Now that we have this in place, let's see why macros are considered powerful.
Let's say that we'd like a JSON representation of our `graphviz` files.
Previously, we'd need to create a `genrule` for the JSON-formatted output, or mutate the existing `genrule` to allow for new arguments.
We'd then need to update `BUILD` files to either invoke the new rule or to pass the arguments to use the correct format.
Using a macro, we can build both with the existing `BUILD` files by extending our macro:

```python
"""
A symbolic macro which processes a `.gv` file into a png.
"""

def _graphviz_impl(name, visibility, src, **kwargs):
    native.genrule(
        name = name,
        visibility = visibility,
        srcs = [src],
        outs = [name + ".png"],
        cmd = "dot -Tpng $< > $@ ",
        **kwargs
    )

    native.genrule(
        name = name + "_json",
        visibility = visibility,
        srcs = [src],
        outs = [name + ".json"],
        cmd = "dot -Tjson $< > $@ ",
        **kwargs
    )

# Macro declaration
graphviz = macro(
    doc = """Create a .png from the source .gv file

    The generated file name will share the same name as the input, but will have a different extension.
    """,
    implementation = _graphviz_impl,
    attrs = {
        "src": attr.label(
            doc = "Graph Files",
            allow_single_file = True,
            configurable = False,
        ),
        "srcs": None,
        "cmd": None,
        "outs": None,
    },
)
```

In the above, we'll see a new `genrule` in the body of the macro's implementation method.
In this genrule, we're defining the target's name to be the `name` attribute passed into the macro suffixed with `_json`.
We're also updating the `graphviz` implementation command to generate JSON output.
Let's try building this:

```sh
$ bazelisk build //macros:basic_build_unfactored_json
INFO: Analyzed target //macros:basic_build_unfactored_json (6 packages loaded, 9 targets configured).
INFO: Found 1 target...
Target //macros:basic_build_unfactored_json up-to-date:
  bazel-bin/macros/basic_build_unfactored.json
INFO: Elapsed time: 7.048s, Critical Path: 0.02s
INFO: 1 process: 1 action cache hit, 1 internal.
INFO: Build completed successfully, 1 total action

$ bazelisk build //macros:filegroup_deps_json
INFO: Analyzed target //macros:filegroup_deps_json (0 packages loaded, 2 targets configured).
INFO: Found 1 target...
Target //macros:filegroup_deps_json up-to-date:
  bazel-bin/macros/filegroup_deps.json
INFO: Elapsed time: 0.112s, Critical Path: 0.00s
INFO: 1 process: 1 action cache hit, 1 internal.
INFO: Build completed successfully, 1 total action
```

Note that we **do not** have a rule in `macros/BUILD` with either the label of `basic_build_unfactored_json` or `filegroup_deps_json`.
However, we can query for it:

```sh
$ bazelisk query '//macros:*'
//macros:BUILD
//macros:basic_build_png
//macros:basic_build_png.png
//macros:basic_build_unfactored
//macros:basic_build_unfactored.gv
//macros:basic_build_unfactored.json
//macros:basic_build_unfactored.png
//macros:basic_build_unfactored_json
//macros:filegroup_deps
//macros:filegroup_deps.gv
//macros:filegroup_deps.json
//macros:filegroup_deps.png
//macros:filegroup_deps_json
//macros:filegroup_png
//macros:filegroup_png.png
```

To develop muscle memory, let's now create a `filegroup` in our macro containing both the JSON and the PNG files.

```python
"""
A symbolic macro which processes a `.gv` file into a png.
"""

def _graphviz_impl(name, visibility, src, **kwargs):
    native.genrule(
        name = name,
        visibility = visibility,
        srcs = [src],
        outs = [name + ".png"],
        cmd = "dot -Tpng $< > $@ ",
        **kwargs
    )

    native.genrule(
        name = name + "_json",
        visibility = visibility,
        srcs = [src],
        outs = [name + ".json"],
        cmd = "dot -Tjson $< > $@ ",
        **kwargs
    )

    native.filegroup(
        name = name + "_filegroup",
        srcs = [
            name,
            name + "_json",
        ],
    )

# Macro declaration
graphviz = macro(
    doc = """Create a .png from the source .gv file

    The generated file name will share the same name as the input, but will have a different extension.
    """,
    implementation = _graphviz_impl,
    attrs = {
        "src": attr.label(
            doc = "Graph Files",
            allow_single_file = True,
            configurable = False,
        ),
        "srcs": None,
        "cmd": None,
        "outs": None,
    },
)
```

We can use the macro-defined filegroups in our `BUILD` file too- let's make a filegroup containing all of our macro-generated files so far:

```python
"""
Example usage of our custom macros.
"""

load(":graphviz.bzl", "graphviz")

exports_files(
    srcs = [
        "basic_build_unfactored.gv",
        "filegroup_deps.gv",
    ],
)

genrule(
    name = "basic_build_png",
    srcs = [
        "basic_build_unfactored.gv",
    ],
    outs = ["basic_build_png.png"],
    cmd = "dot -Tpng < $(locations :basic_build_unfactored.gv) > $@ ",
)

genrule(
    name = "filegroup_png",
    srcs = [
        "filegroup_deps.gv",
    ],
    outs = ["filegroup_png.png"],
    cmd = "dot -Tpng < $(locations :filegroup_deps.gv) > $@ ",
)

graphviz(
    name = "basic_build_unfactored",
    src = "basic_build_unfactored.gv",
)

graphviz(
    name = "filegroup_deps",
    src = "filegroup_deps.gv",
)

filegroup(
    name = "all_output",
    srcs = [
        ":basic_build_unfactored_filegroup",
        ":filegroup_deps_filegroup",
    ],
)
```

We can now build the `//macros:all_output` target:

```sh
$ bazelisk build //macros:all_output
INFO: Analyzed target //macros:all_output (6 packages loaded, 16 targets configured).
INFO: Found 1 target...
Target //macros:all_output up-to-date:
  bazel-bin/macros/basic_build_unfactored.png
  bazel-bin/macros/basic_build_unfactored.json
  bazel-bin/macros/filegroup_deps.png
  bazel-bin/macros/filegroup_deps.json
INFO: Elapsed time: 7.306s, Critical Path: 0.02s
INFO: 1 process: 4 action cache hit, 1 internal.
INFO: Build completed successfully, 1 total action
```

In a few terse expressions, we've quickly expanded the functionality of our repo.

This is both a strength and a weakness of macros.
On the one hand, it gives us an extensible mechanism for reusable, pattern-based rule definitions.
On the other hand, we are now defining rule targets whose labels do not appear in source code and require reading intermediate code to understand how a target is built.
Macros offer a lot of power; however, they come with real cognitive overhead.
Additionally, this modifies how Bazel determines what work needs to occur.

### Bazel Phases

Bazel separates the commands it receives into three distinct phases: `Loading`, `Analysis`, and `Execution`.
The phases determine when `BUILD` files, rules, macros, and their effects on the system are realized, read, and expanded:

#### Loading Phase

The first phase of a build is where Bazel executes `BUILD` files to understand package structures and contents.
Macros, and certain functions, like `glob()`, are evaluated in this phase.
This phase does not stand alone and runs interleaved with the second phase of the build,  `analysis`, to build up a target graph.

#### Analysis Phase

The second phase processes the target graph specified in `BUILD` files to produce an in-memory action graph.
The action graph determines the order of actions to run during the execution phase.
This is the phase in which rule implementations are evaluated.

#### Execution Phase

The third phase executes the actions in the action graph created during the analysis phase.
These actions invoke executables (compilers, scripts) to read and write artifacts.
The execution phase follows the action graph in topological order, building the intermediate artifacts that are used as dependencies later in the execution phase.

## State of the Repo

The `graphviz` macro, and the `genrules` we used to approximate it earlier will now appear in the target graph.
Let's visualize them the way we have been in previous lessons:

```sh
bazelisk query "//..." --output=graph --nograph:factored > visualizations/src/macros_graph_unfactored.gv
dot -Tpng < visualizations/src/macros_graph_unfactored.gv > visualizations/out/macros_graph_unfactored.png
```

Which produces:

[![The overall graph of our repository- showing the new graphviz nodes and visualizations](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/macros_graph_unfactored.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/macros_graph_unfactored.png)

As the top-level graph continues to expand, we can see that a lot of horizontal space is being consumed.
Back in Lesson 2, we first looked at a factored graph, which attempted to save horizontal rendering space by aggregating targets at the same depth/dependency structure in single nodes.
Now that our repository's graph is more complex, let's see how that factorization works at scale:

```sh
bazelisk query "//..." --output=graph > visualizations/src/macros_graph.gv
dot -Tpng < visualizations/src/macros_graph.gv > visualizations/out/macros_graph.png
```

[![The overall graph of our repository- showing the new graphviz nodes and visualizations. This visualization compacts multiple nodes that share the same dependency structure down to save visual space](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/macros_graph.png)](https://raw.githubusercontent.com/nnichols/bite-sized-bazel/refs/heads/master/visualizations/out/macros_graph.png)

This gives us a more compact view of the graph state.
Additionally, we can continue to write queries targeting specific areas of the graph we need to zoom into.

To compare your progress, you can view [these changes on GitHub](https://github.com/nnichols/bite-sized-bazel/tree/v9).

[Previous - Lesson 8: Build Tools](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-8:-Build-Tools)
|
[Next - Lesson 10: Toolchains](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-10:-Toolchains)

## Further Reading

- [Symbolic Macros](https://bazel.build/extending/macros)
- [Symbolic Macro Tutorial](https://bazel.build/rules/macro-tutorial)
- [Rule Authoring Challenges](https://bazel.build/rules/challenges)
- [Output Directory](https://bazel.build/remote/output-directories)
