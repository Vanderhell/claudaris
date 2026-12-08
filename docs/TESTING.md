# Testing

## Build and run

The library test suite is registered with CTest. A strict Release build can be configured and run with:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCLAUDARIS_BUILD_TESTS=ON -DCLAUDARIS_STRICT_WARNINGS=ON
cmake --build build --config Release --parallel
ctest --test-dir build --config Release --output-on-failure
```

Use a separate build directory for Debug builds. With a single-configuration generator, set CMAKE_BUILD_TYPE to Debug or Release at configure time. With a multi-configuration generator, select the configuration with --config for build and -C for CTest.

Test cases are maintained in the tests directory. Optional extended or compiler-specific test targets are controlled by the CMake options documented in the root CMakeLists.txt.

## Direct-call coverage and sanitizer validation ? 2026-12-08

- Direct API call scan: 46/46 public callable functions are called from test source compiled into a CTest-registered executable. This records direct call coverage; it is not branch or exhaustive correctness coverage.
- Sanitizers: MSYS2 Clang 22.1.7, Debug, `-fsanitize=address,undefined` ? configure, build and all registered CTest tests passed.
- Host matrix: GCC 16.1.0 and Clang 22.1.8 (Windows GNU target), Debug and Release; MSVC 19.42.34444.0, Debug and Release ? configure, build and CTest passed.

## ESP32-S3 validation (2026-12-08)

The Arduino ESP32 core 3.3.10 harness reported `CLAUDARIS_ALL_PASS` (46/46 public functions) on ESP32-S3 at 240 MHz. It used 31 samples of 1,000 calls and subtracted a matched no-op loop (29 cycles/call overhead). Per-API adjusted median results are recorded by API index in the captured run output; values at zero are below the timer's effective resolution after subtraction, not zero execution cost. The harness compiler optimization flags and isolated flash, static RAM and stack use were not recorded. These measurements do not establish worst-case execution time.
