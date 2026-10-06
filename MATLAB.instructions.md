---
name: 'MATLAB Standards'
description: 'Coding conventions for MATLAB files'
applyTo: '**/*.m'
---

* On macOS, MATLAB can be found under $HOME/Applications/MATLAB_R20*.app/ or /Applications/MATLAB_R20*.app/
* Matlab tests are run for our Matlab projects generally like `matlab -batch "buildtool test"` from the top level of the project directory where buildfile.m is.
* "buildtool test" generally runs all project tests, but you can choose to run individual tests with [runtests()](https://www.mathworks.com/help/matlab/ref/runtests.html) intrinsic function as usual.
