---
name: 'CMake Standards'
description: 'Coding conventions for CMake files'
applyTo: '**/*.cmake,**/CMakeLists.txt'
---

* We prefer to use Ninja generator, which is specified using the `CMAKE_GENERATOR` environment variable: CMAKE_GENERATOR=Ninja
* Assume CMake 3.26 or newer is available `cmake_minimum_required(VERSION 3.26)`
* Use `cmake_path()` instead of `get_filename_component()`
* Always keep in mind the project might be consumed by FetchContent, therefore paths like CMAKE_SOURCE_DIR and CMAKE_BINARY_DIR should only be used with caution