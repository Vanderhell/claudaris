# Testing and validation

## Coverage

Enabled tests directly call all **46/46** public APIs. The CTest suite contains
44 entries, including the direct/differential API tests and a C++ public-header
smoke test. The tests use deterministic seeds and explicit checks that remain
active in Release.

The randomized suites provide sampled evidence; they do not prove behavior for
all 64-bit inputs. The optional `unsigned __int128` oracle is test-only and
requires compiler support.

## Recorded host results

| Toolchain | Configuration | Result |
|---|---|---|
| MSVC 19.42.34444 | Debug and Release | 44/44 PASS each |
| GCC 16.1.0 | Debug and Release | 44/44 PASS each |
| Clang 22.1.8 | Debug and Release | 44/44 PASS each |
| GCC 13.3.0 ASan | Test suite | 44/44 PASS |
| GCC 13.3.0 UBSan | Test suite | 44/44 PASS |

An installed `find_package(Claudaris)` consumer also passed.

## ESP32-S3

Historical validation on an ESP32-S3 at 240 MHz exercised all 46 APIs with
representative expected values. It was not exhaustive over the full input
domains. Current source revision: **HW NOT VERIFIED**. Historical timing and
footprint figures are in [Performance](PERFORMANCE.md); current per-API timing
and isolated flash/RAM are not measured.

## Build commands

```sh
cmake -S . -B build -DCLAUDARIS_BUILD_TESTS=ON -DCLAUDARIS_STRICT_WARNINGS=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

Use a separate build directory with `CMAKE_BUILD_TYPE=Release` to run the
optimized suite. Test checks remain active in both configurations.
