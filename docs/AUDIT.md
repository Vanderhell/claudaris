# Audit summary

## Public interface

- 46 callable C99 functions are declared under `include/claudaris/`.
- The time-ratio arithmetic helper is private and is excluded from the public
  API count.
- Enabled tests directly call all 46 public functions.
- Current ESP32-S3 API validation: **HW NOT VERIFIED**.

## Validation evidence

| Toolchain/check | Result |
|---|---|
| MSVC 19.42.34444 Debug/Release | 44/44 CTest in each configuration |
| GCC 16.1.0 Debug/Release | 44/44 in each configuration |
| Clang 22.1.8 Debug/Release | 44/44 in each configuration |
| GCC 13.3.0 ASan/UBSan | 44/44 in each configuration |
| Installed `find_package(Claudaris)` consumer | PASS |
| Current ESP32-S3 API validation | **HW NOT VERIFIED** |

No production arithmetic defect was reproduced. The current source has no
mandatory heap or operating-system dependency. Randomized tests are
deterministic evidence, not exhaustive proof over 64-bit domains. The optional
`unsigned __int128` reference is test-only and unavailable on some C99
compilers. Isolated flash and stack bounds have not been measured.

Historical ESP32-S3 measurements are documented in [Performance](PERFORMANCE.md)
and apply to an earlier firmware build.
