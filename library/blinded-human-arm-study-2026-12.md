# Blinded human-arm study: QRNG vs PRNG LLM interactions (design proposal)

**Idea:** https://entropic.science/labs/ideas/blinded-qrng-prng-llm-study (Jachym Fibir, approved 2026-05-10)
**Design package PR:** https://github.com/Entropic-Science/qr-llm-evals/pull/113 (`studies/blinded_human_arm/`)

## What

Does the physical source of the bytes driving token sampling change how a
human experiences an LLM conversation? Within-subject, single-blinded:
each participant has one QRNG-arm and one PRNG-arm session (counterbalanced
blocks of 4), rates a short fixed questionnaire, and every session's claimed
source is audited from the sampler logs rather than trusted.

## What the package contains

- pre-registration skeleton with power analysis (64 pairs; power .85 at d=0.4;
  alpha .05; Wilcoxon robustness check),
- questionnaire instrument (Likert composite + free-text surprise/awkward +
  manipulation and attention checks; no item may mention randomness),
- `blind_assignment.py`: stdlib tool that generates the counterbalanced
  schedule, publishes an HMAC-SHA256 commitment before recruitment, and audits
  the served-session log afterwards (relabelling and assignment reuse are
  caught; self-tested),
- analysis plan with integrity gates (commitment verify, served-log audit,
  entropy-lane spot check via the Qbert0G integrity battery),
- consent flow + data-minimization contract (aggregate-only public reporting),
- recruitment plan (community lane first; ads never name the arms),
- chat-surface contract: one UI, two vLLM endpoints (qr-sampler entropy lane
  on/off), arm-parity checklist (identical prompts, guardrails, decoding).

## Machine-side counterpart

qr-llm-evals' `thesis_prompt_or_physics` asks whether the source changes what
the model *does*; this asks what a person *experiences*. The integrity
argument is shared: qr-sampler's own learnings ("not a fallback" is not
"from a card") is why blinding is verified by log audit, the same stance as
Qbert0G PR #12 (`fleet_audit`) and the tier0 entropy-lane integrity card
(qr-llm-evals PR, companion to #113).

## Next steps (owner decisions)

1. idea author + maintainers review the design package;
2. consent text routed through whoever holds ethics review responsibility;
3. pick the chat surface (Open WebUI suggested by the idea);
4. freeze PREREG (hash committed) before opening recruitment.
