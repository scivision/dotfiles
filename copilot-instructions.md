## Compiler environment selection

On macOS, we typically have created these compiler environment setup scripts in our home directory.

* To use GCC + Gfortran, `source ~/gcc.sh`
* To use GCC 15 (including Gfortran 15) `source ~/gcc-15.sh`
* To use Homebrew Clang + Flang `source ~/clang-homebrew.sh`

## CMake

* we normally use the Ninja generator with CMake by environment variable `CMAKE_GENERATOR=Ninja`
* we run CTest in parallel with the `--parallel` option
