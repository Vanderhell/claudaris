# Claudaris
![CI](https://github.com/Vanderhell/claudaris/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg) ![Language](https://img.shields.io/badge/language-C99-informational.svg)

![Claudaris banner](docs/banner.svg)

Checked arithmetic, saturation, ratios, ranges, alignment and time conversion.

## Why it exists

Embedded safety-critical calculations need explicit overflow status and predictable saturation.

## What is included

- Portable C99-oriented implementation.
- Deterministic integer or fixed-point behavior documented at function level.
- No mandatory heap, threads or operating-system services.
- Separate translation units for selective linking.

## Quick start

```sh
cmake -S . -B build -DCLAUDARIS_BUILD_TESTS=ON
cmake --build build --config Release --parallel
ctest --test-dir build -C Release --output-on-failure
```

For a minimal integration, include only the required public header and compile the matching source unit.

## Documentation

## At a glance

The public surface consists of **46 callable APIs in 46 public headers** under `include/`. The implementation includes one private shared helper alongside the 46 public implementation units. Automated validation currently registers 43 C test programs and one C++ public-header smoke test. State, buffers and output ownership are explicit in each public header contract.

The CMake test option is CLAUDARIS_BUILD_TESTS. The library has no mandatory third-party dependency. Platform-specific link requirements are documented in CMake and the affected API header.

## Validation status

Detailed overflow, rounding, invalid-input, memory-ownership and state rules are defined by the public headers and API reference. Do not infer them from the product name alone.

## License

Apache License 2.0, copyright Vanderhell. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
