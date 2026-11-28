---
title: AetherSim Telemetry Core
domain: Autonomy
status: Incubating
version: 0.1.0
license: Apache-2.0
repo_url: https://github.com/AetherInstitute
summary: Multi-rate sensor fusion replay engine and deterministic flight-control validation harness for unmanned aerial and robotic vehicles.
stack:
  - Rust
  - Python 3.13
  - Arrow / Parquet
  - MAVLink
---
## Overview

**AetherSim Telemetry Core** bridges offline flight-log analytics with closed-loop state-estimation testing, enabling researchers to validate autonomy algorithms against real-world sensor anomalies.

## Core Features

- Deterministic time-step alignment across asynchronous IMU, barometer, magnetometer, and GNSS streams.
- Fault-injection primitives for testing estimator resilience under sensor dropout or clock skew.
- Direct export to Apache Parquet for reproducible notebook and statistical evaluation.
