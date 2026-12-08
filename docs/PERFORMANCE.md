# Performance

## ESP32-S3 observation (2026-12-08)

The current harness ran on ESP32-S3 at 240 MHz with Arduino ESP32 core 3.3.10. It measured each public API using 31 samples of 1,000 calls through a volatile function pointer and subtracted a matched no-op call path. The exact adjusted medians are emitted as `CLAUDARIS_CYCLE_MEDIAN` records indexed in public API declaration order by the harness. A reported value of zero is below effective timer resolution after subtraction, not zero function cost.

Compiler optimization flags, stack use and isolated flash/static RAM were not measured. No worst-case execution-time guarantee is implied by these fixed benchmark inputs. The current record is a performance observation rather than a portable guarantee.
