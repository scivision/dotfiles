---
name: 'Fixed-form Fortran'
description: 'Fixed-form Fortran column rules and portability checks'
applyTo: '**/*.f,**/*.for,**/*.F,**/*.FOR'
---

These rules apply only to fixed-form sources (`.f`, `.for`, `.F`, `.FOR`).
Do not apply them to free-form `.f90` / `.F90` files.

## Columns

- Columns 1–5: optional statement label, integer, typically right-justified. Not a line number. Leave these blank on a continuation line.
- Column 6: continuation. Any character except blank or `0`. Use `&` for new continuations. Do not rewrite an existing non-blank continuation character just to make it `&`.
- Columns 7–72: statement text. Code here must not start before column 7.
- Columns 73 onward are outside the statement field. Text there is truncated by a standard fixed-form compiler. Treat that as a severe error, including comments that were meant to be significant.
- Comment lines: `C`, `c`, or `*` in column 1. A `!` comment is also valid. Do not use tabs. A tab does not advance to a reliable column and will shift the statement field.

## Checking truncation

Error on fixed-form truncation when the compiler can do it:

- gfortran: `-Werror=line-truncation`
- ifx: `-warn truncated_source -diag-error:5194`

Flang and nvfortran don't currently have a flag to error on truncation.
Finish fixed-form edits by compiling the touched files with `gfortran -Werror=line-truncation`.

## Edits

* When a line does not fit in columns 7–72, break it and put `&` in column 6 of the continuation line. Do not let code spill past column 72.

After a non-trivial edit, compile with a second compiler, and always include the `gfortran -Werror=line-truncation` check for fixed-form files.
