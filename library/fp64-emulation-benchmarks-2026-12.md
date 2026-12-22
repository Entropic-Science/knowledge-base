# FP64 on consumer GPUs: cuBLAS Ozaki-style emulation, measured six boards
Author: @vikingdude81 · Date: 2026-12-22 · Status: complete

TL;DR of the full study (benchmarks, DIY reimplementation, raw JSONL, kernel
traces): [vikingdude81/fp64-unlock](https://github.com/vikingdude81/fp64-unlock);
site writeup: https://entropic.science/blog/your-native-fp64-gemm-is-probably-already-emulated

## What

Consumer GeForce caps hardware FP64 at 1/64 of FP32 — a silent wall for
double-precision research workloads (N-body, lattice inference, Gram/spectral
geometry over QRNG point sets). CUDA 13.0 Update 2 (cuBLAS 13.1.0.3) added
opt-in Ozaki-scheme fixed-point FP64 GEMM emulation on integer tensor cores:

    CUBLAS_EMULATE_DOUBLE_PRECISION=1
    CUBLAS_EMULATION_STRATEGY=eager

## Headline results (torch.mm N×N float64, 4096³, medians, own hardware)

| GPU (driver) | native → emulated | ratio |
|---|---|---|
| RTX 5090 (621.47) | 83 → 23 ms | 3.7× |
| RTX 5070 Ti (621.47) | 188 → 31 ms | 6.1× |
| RTX 3060 (621.24) | 721 → 95 ms | 7.6× |
| RTX 3050 (621.24) | 1022 → 135 ms | 7.6× |
| NVIDIA A2 (595.11) | 2263 → 257 ms | 8.8× |

Relative difference vs native FP64 on tested inputs ~1e-15 (accuracy, not
bit-identity; registered error contract, not a universal guarantee).

## The non-obvious finding

Kernel traces (`torch.profiler`, 20-rep confirmed passes): the **default**
no-env-var dispatch on all five consumer boards already launches a
fixed-point emulation family (`cutlass_80_tensorop_d884gemm_*`). The env
vars switch to a newer, faster fused int8 family. Rule: verify the kernel
name, not the env var; probe `cublasGetVersion` on the loaded library, not
the wheel tag.

## Negative results (registered)

- `eigvalsh` p=4096: neutral everywhere at driver 621; slower on 5070 Ti.
- Small-batch skinny batched matmul: 2–5× slower emulated.
- JAX/XLA: env vars changed nothing on tested config (JAX native X64 already
  ~25× faster than torch native at 4096³).

## What it unblocks

FP64-honest workloads on cards people already own, instead of CPU clusters:
the QRNG-driven N-body and lattice lanes can stay on-GPU. Proposal is to
adopt the repo into the org if maintainers want it as shared infrastructure.
