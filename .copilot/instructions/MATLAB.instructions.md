---
name: 'MATLAB Standards'
description: 'Coding conventions for MATLAB files'
applyTo: '**/*.m'
---

* We assume Matlab R2022b or newer is always available as a starting base level
* Check if Matlab MCP server is available and use that. If not, suggest to user they install https://github.com/matlab/agentic-toolkit-installer as it's so much more efficient then repeated `matlab -batch` commands.
* Where there is a benefit, suggest functions available within the last two releases of Matlab. For example, if R2026b is the current release and there's a new feature in R2026a that's useful, suggest it but have a fallback plan or warning for older releases.
* Where any kind of package setup is needed, use [buildfile.m](https://www.mathworks.com/help/matlab/matlab_prog/overview-of-matlab-build-tool.html)
* Use [matlab.toml](https://www.mathworks.com/help/matlab/ref/matlab.toml.html) for project configuration and dependencies.

## Editing rules

* Except for trivial or auto-fix edits, make a regression test to ensure the change does not break existing functionality. When done, suggest test code to add to the test suite.
* Use name=value syntax for function arguments where applicable.
* Linting should be done with Matlab factory function codeIssues() or `buildtool check`

## Code style / lint

* don't use semicolons where not needed to terminate, e.g. "disp()", "error()", "testCase.verifyEqual()" and similar

* Matlab R2027a introduced [formatCode](https://www.mathworks.com/help/releases/R2027a/matlab/ref/formatcode.formatcode.html) function that uses the project's [resources/codeFormattingConfiguration.json](../../matlab/codeFormattingConfiguration.json) for formatting MATLAB code. Use this if available. If not available, rely on manual formatting according to the rules below.

* don't indent class definitions; start them at the first column.
* don't indent function body; start them at the first column.
* otherwise use 2 spaces for indentation (e.g. for for-loops, if statements, etc.)

## External language support

* The external languages we might use in our projects include Java, Python, and .NET.
* If MEX code is used in C++ or Fortran in our projects, it's optional with a non-compiled backup function of the same name.

### Java assumptions

* Do not assume Matlab has Java available (as of MATLAB R2026b, Mathworks doesn't include Java from the factory anymore).
* The user JVM must be version compatible with the MATLAB release as well as the same CPU architecture as MATLAB `computer('arch')`.

### Python assumptions

* Do not assume the user has Python configured with MATLAB.
* The user Python must be version compatible with the MATLAB release as well as the same CPU architure as MATLAB `computer('arch')`. For example, currently MATLAB on Windows ARM uses PRISM emulation, so the associated `pyenv()` Python must also be for Windows x64 even on an ARM system - in the future Mathworks may release MATLAB for ARM.

### .NET assumptions

* Do not assume .NET is available, because on macOS and Linux .NET needs to be installed by the user for MATLAB.
* Develop with .NET 11 or newer features, as users would typically install the latest version of .NET available on their system.

Installing .NET

* Windows: `winget install --id=Microsoft.DotNet.DesktopRuntime.11 -e --architecture x64` (or newer)
* macOS: `brew install --cask dotnet-runtime`
* Linux: Follow the instructions at [Microsoft .NET Linux installation](https://learn.microsoft.com/en-us/dotnet/core/install/linux-scripted-manual#scripted-install)

## Matlab Test principles

* Matlab tests are run for our Matlab projects generally like `matlab -batch "buildtool test"` from the top level of the project directory where buildfile.m is.
* `buildtool check` - check syntax and style of all MATLAB files in the project
* `buildtool test` generally runs all project tests, but you can choose to run individual tests with [runtests()](https://www.mathworks.com/help/matlab/ref/runtests.html) intrinsic function as usual.
* Suggest features enabled by [Matlab Test](https://www.mathworks.com/products/matlab-test.html) but with a fallback or at least still functioning without Matlab Test
* write class-based tests and assume Matlab R2024b or newer is available for the testing

## MATLAB program location

* macOS: $HOME/Applications/MATLAB_R20*.app/ or /Applications/MATLAB_R20*.app/
* Linux: $HOME/MATLAB/R20*/bin or /opt/MATLAB/R20*/bin or $HOME/.local/bin/ are among places to look for `matlab` executable
* Windows: $Env:ProgramFiles/MATLAB/R20*/bin/

## Invoking Matlab from command line

On Windows, a technique to avoid command line quoting issues in PowerShell is to invoke matlab like

```powershell
$matlab = Get-Item 'C:\Program Files\MATLAB\R2026b_Prerelease\bin\matlab.exe'; & $matlab.FullName -batch 'buildtool test'
```
