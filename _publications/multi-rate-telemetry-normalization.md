---
title: "Multi-Rate Telemetry Normalization for High-Frequency Cyber-Physical Systems"
date: 2026-11-08
doc_type: Working Paper
identifier: AEI-WP-004
abstract: Evaluates columnar storage layouts and interpolation strategies for aligning asynchronous inertial, navigation, and actuator streams from autonomous aerial platforms.
---
## Abstract

Empirical analysis of autonomous vehicles requires aligning heterogeneous sensor streams sampled from 10 Hz (GNSS) to 1,000+ Hz (IMU/gyroscope). This working paper benchmarks zero-order hold, linear interpolation, and event-indexed columnar representations across storage footprint and query latency.

## Key Findings

- Columnar Apache Parquet partitioning by subsystem reduces analytical scan times by up to 6.4x compared to raw row-oriented binary logs.
- Preserving native hardware timestamps alongside monotonic boot clocks prevents drift artifacts during multi-sensor fusion replay.
