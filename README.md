# Minimal C++ Project Template

This is a minimal C++ project template using CMake for quickly getting started. It includes a `.clang-format` and `.clang-tidy` which follow Google's C++ style.

## Getting started

First, update `CMakeLists.txt` to use your desired project name.

Then just build it:

```bash
mkdir build
cd build
cmake ..
cd ..
cmake -B build
```

To build the executable with debug info, set the `MAKE_BUILD_TYPE` flag to `Debug` in CMake build command:

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug 
```
