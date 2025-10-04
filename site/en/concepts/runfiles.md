Project: /_project.yaml
Book: /_book.yaml

# Runfiles

A binary target sometimes needs data files, or [data dependencies](/concepts/dependencies#data-dependencies) to run correctly.
The set file files a binary needs in order to run are called **runfiles**.
Bazel makes runfiles available to a binary when run with `bazel run //foo:bar` or `bazel test //foo:bar_test`, but you must make your binary aware of how Bazel handle's runfiles in order to access them.
This document teaches you how to access runfiles in a test or binary.

This document assumes you know [`BUILD` files](/concepts/build-files), [Repositories](/concepts/build-ref#repositories), [targets](/concepts/build-ref#targets), [labels](/concepts/labels), and [dependencies](/concepts/dependencies#types-of-dependencies).


> **Important**: Never hardcode Bazel's internal, canonical repository names (like `_main` or `my_repository+`) into your source code. These are implementation details that can change without warning and will break your build. Always use the **apparent repository name**.

## How to access data files

To give a binary target access to a data file at runtime, you must follow these steps:

1.  **Declare a data dependency** using the `data` attribute in the binary's `BUILD` rule.
2.  **Get an rlocation path** for the data dependency. This is an abstract path that uniquely identifies the file.
3.  **Use a Runfiles library** to convert the rlocation path into a real, accessible path on the filesystem.


### 1. Declare a Data Dependency

The first step is to tell Bazel that your binary or test needs a specific file to run.
Usually you do this by using the **`data` attribute** in your target's `BUILD` rule.

This attribute accepts a list of **Bazel labels** that point to either:

* the data files themselves, or
* targets that produce the data files

When Bazel executes the target, it collects all data dependencies and makes them available in a specific directory structure called the **runfiles tree**.

The following Python example shows how to declare a dependency on a file named `bar.txt` located in the same [package](/concepts/build-ref#packages):

```python
py_binary(
  name = "bar_py",
  srcs = ["bar.py"],
  data = [
    ":bar.txt",
  ],
)
```

When you execute this target using `bazel run //foo:bar_py`, Bazel ensures that `bar.txt` is available to the running program.
However, Bazel may make the file available at different filesystem paths depending on:

* The name of repository containing the data file
* Whether the data file is in the same repository as the binary, or a different one
* Options passed to Bazel via the command line or via [bazelrc files](/run/bazelrc)
* The platform you are building on

In order to access the data file, you must first get its **rlocation path**.

### 2. Get an rlocation path

An **rlocation path** is a stable, virtual path that identifies a data file from the perspective of one Bazel repository.
It is **not** a filesystem path.
To load the data file within your running program, you must get an rlocation path for that data file.

Get an **rlocation path** by either:

* Using the Make Variable substitution `$(rlocation //foo:bar.txt)`, or
* Constructing the rlocation path manually.

##### Using Make Variables

When creating an auxiliary script, a rule, or an executable that is part of the build, you should use the `$(rlocationpath ...)` make variable when possible. This variable converts a Bazel label directly into its corresponding rlocation path for you.

##### Constructing an Rlocation Path Manually

If you cannot use make variables—for example, when the path must be part of your source code—you must construct the rlocation path manually. An rlocation path is a string created by joining two components with a forward slash (`/`):

1.  The **apparent repository name** of the repository containing the data file.
2.  The path to the data file, relative to the root of its containing Bazel workspace.

The format is: **`apparent_repository_name/path/in/repository/to/file`**.

###### Example: Binary and Data File in the Same Repository (`some_repo`)

Consider a scenario where both your test binary and its data file reside in the **same repository**, which is named `some_repo`.

1.  **Apparent Repository Name**: When referencing a file within its own repository, the apparent repository name is the repository's own name, which is **`some_repo`**.
2.  **Path in Repository**: Assume the data file is located at `test_assets/models/box.gltf` relative to the workspace root.

The resulting **Rlocation Path** is:

```
some_repo/test_assets/models/box.gltf
```

###### Example: Binary in `some_repo`, Data File in External Repository

Consider a scenario where your test binary is in the `some_repo` repository, but it needs a data file from an **external repository** named `external_repo`.

1.  **Apparent Repository Name**: The apparent name of the external repository, as seen by the dependent repository (`some_repo`), is **`external_repo`**.
2.  **Path in Repository**: Assume the data file is located at `path/to/data/file.txt` within the `external_repo`'s workspace.

The resulting **Rlocation Path** is:

```
external_repo/path/to/data/file.txt
```

---

### 3. Using a Runfiles Library

Once you have the rlocation path, you must pass it to a language-specific runfiles library. These libraries are typically available as dependencies for major programming languages supported by Bazel, such as Python, C++, and Go.

The library performs the necessary lookup and returns a real, operating-system-dependent filesystem path that your program can use to open and read the file. For example, in Python, the `bazel_tools` package provides the `runfiles` module for this task.