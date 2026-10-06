---
name: 'Fortran'
description: 'Fortran portability checks'
applyTo: '**/*.f,**/*.for,**/*.F,**/*.FOR,**/*.f90,**/*.F90'
---

These rules apply only to all Fortran source files (fixed- and free-form).

## Fortran compilers

On macOS, GNU gfortran and LLVM Flang are the usual compilers.
Resolve them with `command -v gfortran` and `command -v flang`.
With Homebrew, they're under "/opt/homebrew/bin/".

## Edits

* Replace tabs with spaces so that labels, the continuation column, and the statement field land on the real columns.
* Diagnostics should go to standard error, not standard output. In that scoping unit add `use, intrinsic :: iso_fortran_env, only: error_unit` and write with `write(error_unit, FMT)`.
* If a termination is clearly an error, use `error stop` (Fortran 2008) instead of `stop`.

Prefer standard, portable Fortran when changing a file.
Non-standard extensions that one compiler accepts may be a compile or run error on another.
After a non-trivial edit, compile with a second compiler and run tests if possible to check for portability issues.

Fortran namelist is an elegant way to store and retrieve groups of variables in a structured manner.
It allows for easy input and output of related data without having to write extensive parsing code.
When old code is being modernized, consider converting ad-hoc input/output routines to use namelists for better readability and maintainability.
However, namelists aren't appropriate for large data arrays, which may be better as "stream" I/O if not needed to use existing data files.

Fortran `open(access='direct')` and `open(access='sequential')` are common sources of portability issues, as different compilers may have varying support and behavior for these access modes. When there aren't existing data files to read, it's preferred to use `open(access='stream')` for better portability.
