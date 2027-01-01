# Ariadne Foundation

[![Format](https://github.com/ariadne-cps/foundation/actions/workflows/format.yml/badge.svg)](https://github.com/ariadne-cps/foundation/actions/workflows/format.yml)
[![macOS Status](https://github.com/ariadne-cps/foundation/actions/workflows/macos.yml/badge.svg)](https://github.com/ariadne-cps/foundation/actions/workflows/macos.yml)
[![Ubuntu Status](https://github.com/ariadne-cps/foundation/actions/workflows/ubuntu.yml/badge.svg)](https://github.com/ariadne-cps/foundation/actions/workflows/ubuntu.yml)
[![Windows Status](https://github.com/ariadne-cps/foundation/actions/workflows/win.yml/badge.svg)](https://github.com/ariadne-cps/foundation/actions/workflows/win.yml)
[![Sanitizers Status](https://github.com/ariadne-cps/foundation/actions/workflows/sanitizers.yml/badge.svg)](https://github.com/ariadne-cps/foundation/actions/workflows/sanitizers.yml)
[![Coverage Status](https://github.com/ariadne-cps/foundation/actions/workflows/coverage.yml/badge.svg)](https://github.com/ariadne-cps/foundation/actions/workflows/coverage.yml)
[![codecov](https://codecov.io/gh/ariadne-cps/foundation/branch/main/graph/badge.svg)](https://codecov.io/gh/ariadne-cps/foundation)

Ariadne Foundation provides the computational paradigms, logical types and evidence abstractions used by Ariadne. Although independently maintained and usable, this repository is also part of the [Ariadne repository structure](https://github.com/ariadne-cps/ariadne/blob/main/doc/structure.md).

## Features

- Computational paradigm tags distinguish exact, effective, validated and approximate information.
- Boolean, Kleenean and Sierpinskian logical types express decidable, partially decidable and one-sided predicates.
- Effort-based evaluation checks effective predicates and returns finite logical evidence.
- Logical operators and evidence queries combine and interpret the results of predicate checks.
- Witness-based choice selects an alternative whose predicate can be established.
- Representation wrappers support printing the underlying representation of values.

## Dependencies

- A C++20 compiler, CMake and Git are required.
- [Ariadne Utility](https://github.com/ariadne-cps/utility) is the direct production dependency.
- [Ariadne Build](https://github.com/ariadne-cps/build) provides the shared CMake infrastructure; required submodules are initialized by CMake.
- [Ariadne Testing](https://github.com/ariadne-cps/testing) is used only for tests.
- Python 3.11 or later with development headers and [Ariadne Python Common](https://github.com/ariadne-cps/python-common) are required for optional Python bindings.
- Doxygen is optional for generating API documentation; Python 3, BibTeX and Perl are required for citations.

## Build

```bash
git clone https://github.com/ariadne-cps/foundation.git
cd foundation
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release --parallel --target ariadne-foundation bindings
cmake --install build-release --prefix install
```

For C++ only, configure with `-DBUILD_PYTHON_BINDINGS=OFF` and build the `ariadne-foundation` target. Include `ariadne-foundation.hpp` in C++ or import `pyariadne_foundation` when Python bindings are built.

For development, see the [development guide](doc/development.md) for C++ and Python tests, sanitizers and coverage.

Generate the API documentation, including the bibliography, with:

```bash
cmake -S . -B build-release -DDOXYFILE_LATEX=OFF
cmake --build build-release --target doc-html
```

Open `build-release/docs/html/index.html` and select **Manuals** for the
mathematical background on computable analysis, logic and topology. The
catalogue includes the manuals of the configured functional dependencies.
The recovered historical chapters are not current API specifications.

## Scientific methods and attribution

To the best of our knowledge and ability, the scientific methods used in Ariadne Foundation, together with their origins in the scientific literature, are documented in the corresponding Doxygen source code documentation. We distinguish established methods from local implementations and methods supplied by external libraries, and welcome corrections and additional references.

## Contribution guidelines

If you would like to contribute to Ariadne Foundation, please contact the developer:

- Luca Geretti <luca.geretti@univr.it>
