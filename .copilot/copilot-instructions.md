## Editing rules

* Except for trivial or auto-fix edits, make a regression test to ensure the change does not break existing functionality. When done, suggest test code to add to the test suite.
* Ensure on Windows especially that line endings are all LF `\n` use `dos2unix` to accomplish this. For Git-tracked files: `git ls-files -z | xargs -0 dos2unix --add-eol`

## Compiler environment selection

On macOS and Linux, we typically have compiler environment setup scripts in our home directory.
Some examples:

* GCC + Gfortran, `source ~/gcc.sh`
* GCC 15 (including Gfortran 15) `source ~/gcc-15.sh`
* Homebrew Clang + Flang `source ~/clang-homebrew.sh`
* [oneAPI Linux](https://gist.github.com/scivision/196cfa0df761ad4fcace8ff269128f7b#file-oneapi-sh): `source ~/oneapi.sh`

### Windows compiler environments

Such likewise are setup by PowerShell script we provide like:

* GCC + GFortran via [MSYS2](https://gist.github.com/scivision/3e46369ad64aca962ab8c4199af73cc3#file-gcc_ucrt-ps1), `. $HOME/gcc_ucrt.ps1`
* LLVM Flang via [MSYS2](https://gist.github.com/scivision/3e46369ad64aca962ab8c4199af73cc3#file-clang_arm-ps1), `. $HOME/clang_arm.ps1`
* [Intel oneAPI](https://gist.github.com/scivision/196cfa0df761ad4fcace8ff269128f7b#file-oneapi-ps1), `. $HOME/oneapi.ps1`

When a C, C++, or Fortran compiler is needed, ARM64-based Windows computers may have:

* MSYS2 ARM64 Clang compiler
* MSYS2 x86_64 GNU compiler (used through Prism emulation for ARM64 platform)
* Intel oneAPI compiler (used through Prism emulation for ARM64 platform)

## Fortran compilers

While Fortran by design is platform independent, certain compilers are available only on certain OS.

### macOS Fortran compilers

On macOS, GNU gfortran `brew install gcc` and LLVM Flang `brew install flang` are the usual compilers.
Resolve them with `command -v gfortran` and `command -v flang`.
With Homebrew, they're under "/opt/homebrew/bin/" by default.

### Linux Fortran compilers

On Linux (including Windows Subsystem for Linux WSL), in addition to `gfortran` and `flang`, the Intel oneAPI Fortran compiler `ifx` may be available.
If oneAPI is not already enabled (indicated by environment variable FC=ifx or environment variable CMPLR_ROOT set to the oneapi compiler root dirctory) then the oneapi-vars.sh must be sourced.
The default location is `/opt/intel/oneapi/<oneapi_version>/oneapi-vars.sh`.

NVIDIA HPC SDK with Fortran compiler `nvfortran` may be available.
Both the legacy and NextGen nvfortran using LLVMFlang work in this way below.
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
WSL compilers are also available for use on Windows systems.
Intel oneAPI may be available under ${Env:ProgramFiles(x86)}/Intel/oneAPI.
As on Linux, the oneAPI environment is [set](https://gist.github.com/scivision/196cfa0df761ad4fcace8ff269128f7b) by running `${Env:ProgramFiles(x86)}/Intel/oneAPI/<oneapi_version>/oneapi-vars.bat`

Intel oneAPI works on ARM64 Windows systems by Prism, which seems to work for all applications we've tried.
The Intel oneAPI compiler is detected by environment variable `ONEAPI_ROOT` set to an existing path.
If oneAPI compiler is loaded already, use oneAPI compiler instead of Clang MSYS2 compiler.

If there is a need for oneAPI compiler, the oneAPI environment can be loaded by dot-sourcing PowerShell script chained with the CMake or CTest command:

```pwsh
. $HOME/oneapi.ps1 && {cmake, ctest}
```
