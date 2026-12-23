# XIAO ESP32-SAMD21 Zener-avalanche QRNG digitizer: cheap on-board entropy front-end
Author: @vikingdude81 · Date: 2026-12-22 · Status: complete (hardware lane; repo unpublished)

Local lane: `E:\xiao-qrng` (`capture.py`, `qrng_source.py`,
`firmware/qrng_samd21_fallback`) on Seeed XIAO SAMD21 boards
(D0 = A0 as the avalanche input). A candidate low-cost collector front-end
for the distributed-QRNG direction (per-node local entropy instead of a
network round-trip to a remote QRNG).

## Circuit facts learned the hard way

- Zener avalanche needs **≥ ~6 V reverse** to produce usable broadband
  noise: 5 V USB rails are dead (no avalanche regime), so the front-end
  needs a boost stage. An MT3608 boost module was the cleanest of the
  candidates tested.
- The SAMD21 ADC path is good enough for audit-grade sampling once the
  avalanche is real: a **100-seed selftest passes at min-entropy 0.976**
  (5-bit bucket min-entropy, same statistic family as the Qbert0G
  `fleet_audit` and Möbius-anchor batteries).

## Why it matters for the org

The fleet already audits capture archives offline (Qbert0G #12) and the
proposed timer makes that continuous (#13). A per-node digitizer like this
gives each fleet node a locally-auditable entropy source: the same
min-entropy gate applies at capture time instead of after the fact, and
dead-channel failure modes (the class of bug `fleet_audit` caught in the
CipherStone archives) become visible at the board instead of in an archive.

Next step: publish the repo + BOM, then run its raw captures through the
`fleet_audit` battery for an external sign-off before proposing it as a
fleet node standard.
