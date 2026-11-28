---
title: Optimization Kernels
domain: AI Systems
status: Research Preview
version: 0.2.0
license: MIT
repo_url: https://github.com/AetherInstitute/optimization-kernels
summary: High-throughput tensor primitives, quantized linear algebra routines, and cache-aware scheduling kernels for edge and workstation hardware.
stack:
  - C++20
  - CUDA
  - SIMD / AVX-512
  - Python
---
## Overview

**Optimization Kernels** is an experimental benchmark suite and kernel library focused on reducing memory-bandwidth bottlenecks in sparse and low-bitwidth neural inference.

## Focus Areas

- Block-sparse matrix multiplication routines tuned for CPU and consumer GPU architectures.
- Fused dequantization and activation epilogues to minimize DRAM round-trips.
- Micro-benchmark harnesses with cycle-accurate profiling and roofline reporting.
