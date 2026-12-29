# Ariadne Foundation development guide

This guide records the repository-specific development checks. The production
library can be built without Python bindings; enable them explicitly when
running the Python binding tests.

## C++ and Python tests

Install pytest for the Python interpreter selected by CMake, then configure a
Debug build with Python tests enforced:

```bash
python -m pip install pytest
cmake -S . -B build-debug -DCMAKE_BUILD_TYPE=Debug -DPYTHON_ENFORCE_TESTS=ON
cmake --build build-debug --parallel --target tests
ctest --test-dir build-debug -LE python --output-on-failure
ctest --test-dir build-debug -L python --output-on-failure
```

The two CTest invocations run the C++ and Python-labelled tests separately.
Python bindings require Python 3.11 or later with development headers and the
Python-common submodule, which CMake initializes when bindings are enabled.

For a C++-only build, configure with `-DBUILD_PYTHON_BINDINGS=OFF`.

## Sanitizers

The Sanitizers workflow runs separate Debug jobs on Ubuntu with Clang:
ThreadSanitizer for data races, and AddressSanitizer plus
UndefinedBehaviorSanitizer for memory errors and undefined behaviour.
Python bindings are disabled in these jobs.

## Coverage

Configure a separate Debug build with coverage enabled:

```bash
cmake -S . -B build-coverage -DCMAKE_BUILD_TYPE=Debug -DCOVERAGE=ON
cmake --build build-coverage --parallel --target coverage
```

On Ubuntu, coverage is generated with GCC and lcov. On macOS, it is generated
with AppleClang and LLVM coverage tools.
