---
name: 'CMake Standards'
description: 'Coding conventions for CMake files'
applyTo: '**/*.cmake, **/CMakeLists.txt'
---

## CMake and CTest binary exectuables

CMake and CTest executables are typically located in the following directories based on the operating system and installation method:

* macOS with Homebrew: /opt/homebrew/bin/
* Linux with apt: /usr/bin/
* Linux with snap: /snap/bin/
* Windows with CMake installer: $env:ProgramFiles/CMake/bin/

## CMake environment variables

When available, we prefer to use Ninja generator, which is specified using the `CMAKE_GENERATOR` environment variable: CMAKE_GENERATOR=Ninja
