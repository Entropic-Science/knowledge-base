# Möbius randomness anchor: a theorem-anchored ruler for QRNG stream audits
Author: @vikingdude81 · Date: 2026-12-22 · Status: complete

Toolkit: [vikingdude81/qrng-analysis-toolkit](https://github.com/vikingdude81/qrng-analysis-toolkit)
(`measures/mobius_anchor.py`, entry point `run_mobius_anchor.py --N 2000000`).

## What

The Riemann Hypothesis was certified 2026-11-21 (public Lean+Mathlib joint
statement, Alpooge/Claude Lean proof), which makes the Möbius growth bound
`M(n) = O(n^{1/2+eps})` theorem-grade. The anchor uses the deterministic
Möbius function μ(n) over squarefree n, binarized to a bit sequence, as a
**reproducible reference ruler** for randomness audits: a real entropy source
should sit inside the band traced by seeded fair-coin walks on the same
battery, and structured or dead sources should leave it. It complements —
never replaces — min-entropy certification.

## Battery (shared with the anchor)

monobit z, block chi-square (128), longest-run, serial correlation, 5-bit
min-entropy; the anchor's Mertens walk is compared against 200 seeded coin
walks on the same statistics. Sieve correctness carries an exact sanity
certificate: squarefree density must equal 6/π² ≈ 0.6079.

## First fleet run (488 archived streams)

- 480/488 in-band;
- the anchor's battery flagged `cipherstone_qbert_raw` files as **constant**
  (min-entropy 0.000) — a dead capture channel found by the audit, not by
  the capture pipeline;
- streams with n ≤ 3,100 bits (cpu_hwrng_bcrypt, outshift,
  quantum_hardware_256bit) return **inconclusive** serial-correlation
  verdicts at that n — reported as inconclusive, never as biased.

Adversary fixtures verify discrimination: biased p=0.55 caught (z≈43),
duplicate-block caught (min-entropy 0.46).

## Grade discipline (the transferable part)

Anchor bands are theorem-anchored asymptotics; finite-N numbers are
empirical grade and cite the certification date as warrant, not the
theorem's content. Only tests with a closed-form iid null enter the
multiplicity pool; screening heuristics keep consecutive+cooldown gates and
never get fabricated p-values.

## Proposed next step for the org

Wire the anchor battery as a second ruler beside Qbert0G `fleet_audit`
(#12/#13): two independent structural checks on the same capture windows —
QRNG-source health and theorem-anchored band membership — feeding the same
tri-state vocabulary used by qr-llm-evals #114.
