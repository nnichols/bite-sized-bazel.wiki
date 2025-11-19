# Getting Started

## Creating A Repository

Throughout this guide, we'll use [Bazel](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#bazel) to build a monorepo comprising multiple deployable applications with shared libraries.
To start, we'll need to create the repository itself.

```sh
mkdir bite-sized-bazel
cd bite-sized-bazel
git init
```

Great!
We now have an empty git repository to work with.

Now we need to add some basic documentation files for everyone to follow along with.
For this repository, we'll be using the [MIT License](https://opensource.org/license/mit/) to make the contents as freely available as possible.
For your own projects, choose a license that fits your needs.
We'll also create a README to share basic documentation with users.

## Installing Bazel

Bazel supports a variety of operating systems, including Linux, macOS, and Windows.

Bazel is available on most package managers, and they maintain official installation instructions for each platform.
You can find the official installation instructions on the [Bazel website.](https://bazel.build/install)
We recommend installing and using Bazel with [Bazelisk](https://github.com/bazelbuild/bazelisk).
[Bazelisk](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#bazelisk) is a launcher for Bazel that selects the appropriate version of the tool from repository-level configuration.

While our instructions will generally use the `bazelisk` command from the CLI, almost every use can be replaced with `bazel` with the same result.
Once you have everything installed, you can verify the installation by running:

```sh
$ bazelisk version
Bazelisk version: 1.22.1
Build label: 8.3.1
Build target: @@//src/main/java/com/google/devtools/build/lib/bazel:BazelServer
Build time: Mon Jun 30 16:26:17 2025 (1751300777)
Build timestamp: 1751300777
Build timestamp as int: 1751300777

# Alternatively

$ bazel version
Bazelisk version: 1.22.1
Build label: 8.3.1
Build target: @@//src/main/java/com/google/devtools/build/lib/bazel:BazelServer
Build time: Mon Jun 30 16:26:17 2025 (1751300777)
Build timestamp: 1751300777
Build timestamp as int: 1751300777
```

Once you see output similar to the above, you're ready for the next step.

## Setting Bazel Up

Since this guide will be pinning specific versions, we'll set up a `.bazelversion` file.
This ensures that everyone working in our repo is using the same version of Bazel.

```sh
echo "8.3.1" > .bazelversion
```

To begin using Bazel, we'll need to create a `MODULE.bazel` file in the root of the repository.
This file declares the root [module](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#module) for the [repository](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#repository), and will be used to manage dependencies in the future.

Let's create that file now.

```python
"""
The project's root module.
This declares what dependencies the entire project relies upon, and binds them to their version.
"""

module(name = "bite-sized-bazel", version = "1.0")
```

This declares a module named `bite-sized-bazel` at version `1.0`, which represents the entire repository.
Now that we have a `MODULE` declared, we can execute our first [build](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary#build-command):

```sh
$ bazelisk build
Your request is correct, but requested an empty set of targets. Nothing will be built.
INFO: Found 0 targets...
INFO: Elapsed time: 0.276s, Critical Path: 0.00s
INFO: 1 process: 1 internal.
INFO: Build completed successfully, 1 total action
```

Bazel indicated that the build was successful, but there were no targets to build.
That's expected- we haven't defined any targets yet.
At this point, you should notice several new files and directories in the repository.
Some of these will be important for bookkeeping later, and some can be safely ignored.

Here's a brief overview of what was created:

- `bazel-bite-sized-bazel/`: This is a symlink to what Bazel calls the `execRoot`.
  The `execRoot` is the working directory for Bazel builds, and contains all of the files that Bazel needs to build the project.
  Bazel intentionally hides the physical location of the `execRoot` from the actions it executes, so this symlink provides a consistent way to access it.
  Every action will access information relative to this directory.
  In remote builds, or builds executed in containers, the execution will mimic this structure.
- `bazel-bin/`: This is a symlink to the most recently built binaries.
  As we build targets, executable output files will be placed in this directory.
  Bazel will always create this symlink, even if there are no built targets.
- `bazel-out/`: This is a symlink to what Bazel calls the `outputPath`.
  All of the output files from builds will be placed in this directory.
  This includes compiled binaries, intermediate files, and more.
- `bazel-testlogs/`: This is a symlink to the most recently built test logs.
  As we run tests, the output files will be placed in this directory.
  Bazel will always create this symlink, even if there are no test results.
  Test logs are special cases of output files, and are stored separately for convenience.
- `MODULE.bazel.lock`: This is a lockfile that Bazel uses to manage dependencies.
  As we add dependencies to the project, this file will be updated to reflect the exact versions of each dependency.
  This ensures that builds are reproducible, and that everyone working on the project is using the same versions of dependencies.
  That includes transitive dependencies as well.

The concrete lock file is important to share and keep in the repository.
The symlinks point to filesystem specific locations for binary output, and should not be committed to the repository.
Let's add them to our `.gitignore` file now.

```gitignore
# Ignore Bazel output directories

bazel-*
bazel-bin
bazel-out
bazel-testlogs
```

At this point, we have a Bazel repository with no targets defined and the Bazel CLI installed.
To compare your progress, you can view [these changes on GitHub](https://github.com/nnichols/bite-sized-bazel/tree/v1).

[Next - Lesson 2: Creating Packages](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-2:-Creating-Packages)

## Further Reading

- [Bazel Installation Guide](https://bazel.build/install)
- [Bazel Lockfiles](https://bazel.build/external/lockfile)
- [Bazel Output Directories](https://bazel.build/remote/output-directories)
- [The Starlark Language](https://bazel.build/rules/language)
