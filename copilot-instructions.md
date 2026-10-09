## Editing rules

* Except for trivial or auto-fix edits, make a regression test to ensure the change does not break existing functionality. When done, suggest test code to add to the test suite.

## Compiler environment selection

On macOS and Linux, we typically have compiler environment setup scripts in our home directory.
Some examples:

* GCC + Gfortran, `source ~/gcc.sh`
* GCC 15 (including Gfortran 15) `source ~/gcc-15.sh`
* Homebrew Clang + Flang `source ~/clang-homebrew.sh`
* [oneAPI Linux](https://gist.github.com/scivision/196cfa0df761ad4fcace8ff269128f7b#file-oneapi-sh): `source ~/oneapi.sh`

On Windows, compiler environments likewise are setup by PowerShell script we provide like:

* GCC + GFortran via [MSYS2](https://gist.github.com/scivision/3e46369ad64aca962ab8c4199af73cc3#file-gcc_ucrt-ps1), `. $HOME/gcc_ucrt.ps1`
* LLVM Flang via [MSYS2](https://gist.github.com/scivision/3e46369ad64aca962ab8c4199af73cc3#file-clang_arm-ps1), `. $HOME/clang_arm.ps1`
* [Intel oneAPI](https://gist.github.com/scivision/196cfa0df761ad4fcace8ff269128f7b#file-oneapi-ps1), `. $HOME/oneapi.ps1` 

## CMake

* we normally use the Ninja generator with CMake by environment variable `CMAKE_GENERATOR=Ninja`
* we run CTest in parallel with the `--parallel` option

CMake and CTest executables are typically located in the following directories based on the operating system and installation method:

* macOS with Homebrew: /opt/homebrew/bin/
* Linux with apt: /usr/bin/
* Linux with snap: /snap/bin/
* Windows with CMake installer: $env:ProgramFiles/CMake/bin/

## Fortran compilers

While Fortran by design is platform independent, certain compilers are available only on certain OS.

### macOS Fortran compilers

On macOS, GNU gfortran `brew install gcc` and LLVM Flang `brew install flang` are the usual compilers.
Resolve them with `command -v gfortran` and `command -v flang`.
With Homebrew, they're under "/opt/homebrew/bin/" by default.

### Linux Fortran compilers

On Linux, in addition to `gfortran` and `flang`, the Intel oneAPI Fortran compiler `ifx` may be available.
If oneAPI is not already enabled (indicated by environment variable FC=ifx or environment variable CMPLR_ROOT set to the oneapi compiler root dirctory) then the oneapi-vars.sh must be sourced. 
The default location is `/opt/intel/oneapi/<oneapi_version>/oneapi-vars.sh`.

NVIDIA HPC SDK with Fortran compiler `nvfortran` may be available.
The default location is under `/opt/nvidia/hpc_sdk`. 
A source script to enable nvfortran is like:

```sh
NVCOMPILERS=/opt/nvidia/hpc_sdk

export MODULEPATH=$NVCOMPILERS/modulefiles:$MODULEPATH

# Debian-like distros e.g. Ubuntu may need "apt install environment-modules" and then reboot
module load nvhpc
```

### Windows Fortran compilers

GCC and Flang are available via MSYS2.
Intel oneAPI may be available under ${Env:ProgramFiles(x86)}/Intel/oneAPI.
As on Linux, the oneAPI environment is [set](https://gist.github.com/scivision/196cfa0df761ad4fcace8ff269128f7b) by running `${Env:ProgramFiles(x86)}/Intel/oneAPI/<oneapi_version>/oneapi-vars.bat`

## MATLAB program location

* macOS: $HOME/Applications/MATLAB_R20*.app/ or /Applications/MATLAB_R20*.app/
* Linux: $HOME/MATLAB/R20*/bin or /opt/MATLAB/R20*/bin or $HOME/.local/bin/ are among places to look for `matlab` executable
* Windows: $Env:ProgramFiles/MATLAB/R20*/bin/