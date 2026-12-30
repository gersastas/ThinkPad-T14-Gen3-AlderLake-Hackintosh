# Benchmarks

## Geekbench 7.1.2 (macOS AVX2) — Metal

macOS 26.7.4 (25G429); device shown as Intel(R) TGL Unknown. Recorded user screenshots. Overall GPU score: **684**, with the application warning about failed validation. 8/11 nonzero; 3/11 zero. Do not compare the total with a successful benchmark.

| Workload | Score |
|---|---:|
| Background Blur | 14302 |
| Face Tracking | 0 |
| Super Resolution | 0 |
| Horizon Detection | 10701 |
| Photo Filter | 9833 |
| Video Filter | 8718 |
| RAW | 8534 |
| Feature Matching | 7106 |
| Path Tracer | 6026 |
| Particle Physics | 0 |
| Fluid Simulation | 3194 |

Similar zero-score symptoms have been reported by other WhateverXe users: https://github.com/b00t0x/WhateverXe/issues/182 and https://github.com/b00t0x/WhateverXe/issues/200. The root cause on this device is not established.

## CPU

Several different topology experiments produced varying scores; record separate reproducible results (configuration, power source, versions, temp/clock if available) before choosing a baseline.

### Recorded CPU run — 2026-12-30

| Geekbench | OS | Reported topology | Single-Core | Multi-Core |
|---|---|---|---:|---:|
| 7.1.2 (macOS AVX2) | 26.7.4 (25G429) | 4 cores / 16 threads | 1268 | 4122 |

[Original run screenshot (metadata removed)](../screenshots/06-geekbench-cpu.png).

The reported topology differs from the i7-1260P's hardware topology (12 physical cores, 16 threads). This is one recorded run, not a validated performance baseline; power source, temperatures, and clock speeds during the run are not established.
