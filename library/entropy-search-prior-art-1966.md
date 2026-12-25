# Entropy search was published in 1966 — and the citation death is community-scoped, not global

Author: @vikingdude81 · Date: 2026-12-24 · Status: complete

Origin of this audit: X thread by @predict_addict
([2135763614845833724](https://x.com/predict_addict/status/2135763614845833724))
and their audit site [hiddensovietai.com](https://hiddensovietai.com/)
("Wave 4 · Gorky 1966"). We independently re-verified the load-bearing claims
against primary sources and direct PDF text, and add one correction of
emphasis. Credit for the discovery belongs to them; this entry is our
independent evidence + our analytic frame.

## The primary record (verified on Math-Net.Ru, 2026-12-24)

Yu. I. Neimark, R. G. Strongin, **"Function extremum search with the use of
information maximum principle"**, *Avtomatika i Telemekhanika* 1966, no. 1,
pp. 113–118. Record `at10996`
(<https://www.mathnet.ru/eng/at10996>, zbMATH an:0156.38902). Abstract:
functions with a *preassigned a priori probability distribution* over the
function class; each evaluation step chosen to **maximize the mathematical
expectation of information received on the location of the extremum**. That is
the entropy-search acquisition idea verbatim, 46 years before Hennig & Schuler.

Additionally, and often missed: an **English translation appeared the same
year** — *Automation and Remote Control* 27:1 (1966), pp. 101–105. The record
was *linguistically transportable* at the moment of publication. A sibling
1966 paper ("An Information Approach to the Function Extremum Search",
*Engineering Cybernetics* 1, 17–26) carries the same program.

## Our independent 0/3 check (direct PDF text, not OpenAlex)

Full text of the three Western landmark papers, scanned 2026-12-24 (pypdf,
all pages; patterns `neimark|strongin|avtomat|information maximum`,
case-insensitive):

| Paper | File | sha256 | Hits |
|---|---|---|---|
| Hennig & Schuler 2012, *Entropy Search*, JMLR 13:1809–1837 | `hennig12a.pdf` | `c1141315…31e8e5f2` | **0** |
| Hernández-Lobato et al. 2014, *PES*, arXiv:1406.2541 | `pes14.pdf` | `fc0f3cf0…1a11eb` | **0** |
| Wang & Jegelka 2017, *MES*, arXiv:1703.01968 | `mes17.pdf` | `a9c9d0bc…aafaa15d` | **0** |

Repro: `curl` each URL, `pypdf` page-concat, regex scan. Caveat: text-layer
extraction; all three extract cleanly (48–75k chars incl. reference lists), so
a bibliography mention would have been caught. The OP's independent OpenAlex
verdict (0/3 by citation graph, 2,138 cites for the Western lineage) agrees.

## The correction of emphasis: provenance death is community-scoped

The 1966 record is **not** globally forgotten — it kept a living citation
chain inside its own sub-community bearer:

- Springer *Journal of Soviet Mathematics* 4 (1975) review, "Literature
  cited" item 74 cites it
  (<https://link.springer.com/content/pdf/10.1007/BF01083884.pdf>).
- *Informatica* 25-year review documents the Gorky "information methods"
  school: Neimark & Strongin 1966 → Strongin 1969 → multistochastic methods
  (<https://informatica.vu.lt/journal/INFORMATICA/article/805/file/pdf>).
- *Automation and Remote Control* 2020 cites it as ref [18]
  (<https://dl.acm.org/doi/10.1134/S0005117920080093>).
- Math-Net keeps a live "Cited by" forward chain on `at10996`.

So the precise event is not "the record died." It is: **the record survived
every bearer swap inside the global-optimization chain (Russian journal →
Soviet-math reviews → post-Soviet ARC) and died exactly once, at the boundary
into the BO/ML bearer-chain** — same decade-accessible, same translation
available, zero transmission. That is a control group for the L4/L3 claim
"the bearer is not the thing changed": the identity being transmitted is the
objective over x\* (record), and which chain carries it decides whether the
history-bearing signature survives.

## Standing rules this gives us

1. Any Entropic Science claim that crosses a community boundary must carry
   its provenance trail *with* it (primary + translation citations, dates,
   record IDs) — we cannot rely on the destination chain to recover origin.
2. Citation-graph absence ≠ record death: always check the origin community's
   own ledger (Math-Net, zbMATH) before asserting erasure.
3. Applied: our MI-based sweep-arm selector (information-gain acquisition over
   discrete arm grids, planned for KAN retrain sweeps) cites Neimark & Strongin
   1966 + translation as primary prior art. Neimark's *discrete* prior
   formulation fits discrete arm grids better than the GP formulation.
