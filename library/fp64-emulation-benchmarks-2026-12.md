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

## Headline results (torch.mm N×N float64, 4096³, **`randn` inputs**, medians, own hardware)

| GPU (driver) | native → emulated | ratio |
|---|---|---|
| RTX 5090 (621.47) | 83 → 23 ms | 3.7× |
| RTX 5070 Ti (621.47) | 188 → 31 ms | 6.1× |
| RTX 3060 (621.24) | 721 → 95 ms | 7.6× |
| RTX 3050 (621.24) | 1022 → 135 ms | 7.6× |
| NVIDIA A2 (595.11) | 2263 → 257 ms | 8.8× |

Relative difference vs native FP64 on tested inputs ~1e-15 (accuracy, not
bit-identity; registered error contract, not a universal guarantee).

**Input-distribution limitation (fleet-verified, four boards, two architecture
families):** these ratios hold for `randn`-style inputs. Widening the input
exponent range to 10⁻³⁰…10³⁰ removes the speedup entirely — the wide/narrow
ratio falls to **0.90–0.99× (no win)** on all four tested boards (e.g. the
NVIDIA A2's emulated time goes 257 ms → 2283 ms while native time is
data-independent). Int8-limb schemes pay cost per significant limb pair, and
the limb count grows with exponent spread. Range-normalize float64 inputs
before expecting any gain; the study's `qrng_gram_audit.py --float-input`
probe reproduces this.

## The non-obvious finding

Kernel traces (`torch.profiler`, 20-rep confirmed passes): the **default**
no-env-var dispatch on all five consumer boards already launches a
fixed-point-emulation-*like* family (`cutlass_80_tensorop_d884gemm_*`). The
env vars switch to a different, faster fused int8 family
(`cublasLt_fused_imma_dgemm_kernel_sm80`). The kernels are closed-source:
the internal arithmetic-strategy mapping (fixed-point vs hardware FP64) is
**inferred from kernel names and timings**, not established by instruction-
level evidence; the kernel-name changes themselves are directly measured.
Rule: verify the kernel name, not the env var; probe `cublasGetVersion` on
the loaded library, not the wheel tag.

## Negative results (registered)

- `eigvalsh` p=4096: neutral everywhere at driver 621; slower on 5070 Ti.
- Small-batch skinny batched matmul: 2–5× slower emulated.
- JAX/XLA — **resolved 2026-12-22 by the HLO probe** (`demos/jax_hlo_fp64_probe.py`,
  `evidence/jax_probe_2026-12-22/`): with `jax[cuda13]` 0.7.2 and
  `JAX_ENABLE_X64=1`, the 5090 goes 80.0 → 46.8 ms (1.71×) under the env
  vars while the lowered HLO is **byte-identical** across runs — JAX
  delegates the dot to cuBLAS, so the emulation lives entirely below the
  trace layer and is invisible in HLO whether active or not. On an RTX
  A2000 (X99, driver 595.112.07) the env vars are ignored outright
  (bit-identical timings) — support is a per-board × per-cuBLAS matrix.
  **2026-12-23 update** (`evidence/jax_probe_2026-12-23/`): on a rented
  RTX PRO 6000 Blackwell (HF Space, driver 620.73.04) the same probe with
  `jax[cuda13]` wheels gives 91.8 → 7.47 ms (**12.3×**) — biggest JAX-side
  win to date — while the *same card same day* on `jax[cuda12]` wheels
  (cuBLAS 12.9.1 in-image) ignored the env vars bit-for-bit. The matrix
  axis is the cuBLAS the stack loads, not the image tag or driver.
  Two visibility gotchas one level up: jax ≥ 0.7 silently truncates
  float64 to float32 unless `JAX_ENABLE_X64=1`, and earlier "changed
  nothing" runs predate the CUDA 13 JAX wheel, so stack version is part
  of the support matrix.

## What it unblocks

FP64-honest workloads on cards people already own, instead of CPU clusters:
the QRNG-driven N-body and lattice lanes can stay on-GPU. Proposal is to
adopt the repo into the org if maintainers want it as shared infrastructure.
