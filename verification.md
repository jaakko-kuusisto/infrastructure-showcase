# Infrastructure verification

Observation date: 25 December 2026

## Self-hosted infrastructure

Four registered Linux CI runners were online
at the time of observation.

## Development environment

| Component | Configuration |
|---|---|
| Operating system | Arch Linux |
| Architecture | x86-64 |
| Processor | AMD Ryzen 9 9950X3D |
| Logical processors | 32 |
| Installed memory | 32 GB |
| CMake | 4.5.2 |
| Ninja | 1.13.2 |
| Clang | 23.1.7 |
| GCC | 16.2.1 |

## Observed CI activity

| Project | Recent runs | Passed | Failed |
|---|---:|---:|---:|
| Dwarf Engine | 10 | 10 | 0 |
| ScriptEngine | 10 | 4 | 6 |

The observed ScriptEngine failures occurred in
pull-request workflows. Both displayed develop
branch runs succeeded.

These are point-in-time observations, not
long-term reliability statistics.

## Reproduced compiler verification

Dwarf C 0.3.1 was independently built and tested
using GCC and Clang as host compilers.

All 28 compiler-specific test groups passed
under both configurations.

A multi-module example was compiled using
both native C backends, producing identical
program output and generated-code hash manifests.

## Limitations

Runner availability is a point-in-time observation.
No uptime, throughput or security certification
is claimed.

The complete ScriptEngine build has outstanding
toolchain compatibility issues.
