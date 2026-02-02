# Bite-Sized Bazel

This wiki contains bite-by-bite lessons to help understand the Bazel build system.
The lessons build upon each other incrementally, and [develop the repository](https://github.com/nnichols/bite-sized-bazel) to which this wiki is attached.

## Lesson Plan

- [Lesson 1: Installing Bazel](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-1:-Installing-Bazel)
  - Installs Bazel on your machine and sets up the repository as a Bazel project.
- [Lesson 2: Creating Packages](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-2:-Creating-Packages)
  - Creates a few basic packages, links them together, and explores the target graph.
- [Lesson 3: Building Artifacts](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-3:-Building-Artifacts)
  - Installs Java and Python, and builds executable binaries with both languages.
- [Lesson 4: Dependency Management](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-4:-Dependency-Management)
  - Develops internally usable Java and Python libraries, and downloads external artifacts from Maven Central and PyPI.
- [Lesson 5: Executing Tests](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-5:-Executing-Tests)
  - Writes and runs unit tests for both Java and Python code.
- [Lesson 6: General Rules](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-6:-General-Rules)
  - Explores the built-in general rules provided by Bazel.
- [Lesson 7: Authoring Rules](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-7:-Authoring-Rules)
  - Extends Bazel by writing custom rules in Starlark.
- [Lesson 8: Build Tools](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-8:-Build-Tools)
  - Introduces `buildifier` and `buildozer` for the programmatic manipulation of BUILD and .bzl files.
- [Lesson 9: Symbolic Macros](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-9:-Symbolic-Macros)
  - Extends Bazel by creating a symbolic macro which generates multiple targets at once
- [Lesson 10: Toolchains](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-10:-Toolchains)
  - Extends Bazel with rules which have system-specific dependencies.
- [Lesson 11: Advanced Toolchains](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-11:-Advanced-Toolchains)
  - Extends Bazel with rules that require their own, language-specific source code
- [Lesson 12: Stardoc](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-12:-Stardoc)
  - Generating API documentation for custom Starlark rules.
- [Lesson 13: Aspects](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-13:-Aspects)
  - Communicating additional information along the edges of the build graph.
- [Lesson 14: Modifying The Source Tree](https://github.com/nnichols/bite-sized-bazel/wiki/Lesson-14:-Modifying-The-Source-Tree)
  - Develops executable targets that update the repository's source code.

## Additional Resources

- [Further Reading](https://github.com/nnichols/bite-sized-bazel/wiki/Further-Reading)
  - A curated list of external resources to reference while completing lessons.
- [Glossary](https://github.com/nnichols/bite-sized-bazel/wiki/Glossary)
  - The most important terms to understand while learning Bazel.
