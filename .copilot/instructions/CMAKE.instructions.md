---
name: 'CMake Standards'
description: 'Coding conventions for CMake files'
applyTo: '**/*.cmake,**/CMakeLists.txt,**/CMakePresets.json,**/CMakeUserPresets.json'
---

## Editing rules

* Assume CMake 3.26 or newer is available `cmake_minimum_required(VERSION 3.26)`
* Use `cmake_path()` instead of `get_filename_component()`
* Always keep in mind the project might be consumed by FetchContent, therefore paths like CMAKE_SOURCE_DIR and CMAKE_BINARY_DIR should only be used with caution

## CMake and CTest binary exectuables

CMake and CTest executables are typically located in the following directories based on the operating system and installation method:

* macOS with Homebrew: /opt/homebrew/bin/
* Linux with apt: /usr/bin/
* Linux (including WSL) with snap: /snap/bin/
* Windows with CMake installer: $env:ProgramFiles/CMake/bin/

## CMake debugging

* `cmake -Wnon-target-directive` can be used to detect non-target specific directives. Having such directives is not an error, but should be minimized to avoid spilling option scope into subprojects and subdirectories.
* if "ctest" on a project gets a 0xc0000135 error, it usually indicates that a required DLL is missing from the environment.
Always make sure to dot-source the appropriate compiler environment script before running CMake or CTest.

## CMake workflow syntax

* When wanting to use a fresh workflow environment, be sure the `--fresh` option is *after* `--workflow <presetName>` otherwise a command line error will result. That is `cmake --workflow <presetName> --fresh` is correct order.

## CMake environment variables

When available, we prefer to use Ninja generator, which is specified using the `CMAKE_GENERATOR` environment variable: CMAKE_GENERATOR=Ninja

## CTest options

* CTest on Windows should be run with option `--interactive-debug-mode=0` to prevent modal popups from interrupting automated workflows.
* we run CTest in parallel with the `--parallel` option
## CMake internal development

When building CMake itself (say to bugfix or add a feature) here are some guidelines:

* On Windows, use Visual Studio.
* If absolutely needing to use WSL, special procedures are required. First, `cmake -DCMake_VERSION_NO_GIT=ON` should be used to avoid Git-related issues within the WSL environment. Second, CMake source must be Git cloned to the WSL file system as the Windows-WSL filesystem gateway is extremely slow to the point of being unusable.
