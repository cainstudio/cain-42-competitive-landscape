# Evidence map — every claim used in this comparison

A claim that does not resolve to a bundle, a verifier or a recorded run is marked **UNBACKED** and is not used in [LANDSCAPE.md](LANDSCAPE.md).

| # | Claim | Status | Evidence | Limit |
|---|---|---|---|---|
| 1 | The action boundary refuses forged, replayed, expired, mismatched and scope-escalated permits; 27/27 adversarial cases, 0 unauthorized effects | **BACKED — sealed** | `e102-persistent-organism-2026-11-19/e11` in [the atlas](https://github.com/cainstudio/cain-42-rsi-evidence/tree/main/bundles/e102-persistent-organism-2026-11-19) | Loopback, three OS processes, one host — not the production MCPGate |
| 2 | A kill order produced 0 effects after the fence | **BACKED — sealed** | same bundle, resource ledger order | Same host; first counter was replaced (disclosed) |
| 3 | Evidence heads are notarized by a 3-of-4 PBFT quorum | **BACKED — sealed + live** | [cain-42-pbft-cluster](https://github.com/cainstudio/cain-42-pbft-cluster); hourly proof at `/proof/bundle/hourly-proof/` | Vendor-operated, one admin domain; two safety incidents; mr-03 quarantined |
| 4 | 695 sealed bundles with manifest, Merkle root and seal | **BACKED — verifiable** | [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence) | Seal = re-verification at sealing time, not truth |
| 5 | A third party can verify a record offline without CAIN code | **BACKED — recorded** | [re-analysis 50/50, 0 mismatches](https://github.com/cainstudio/cain-42-rsi-reanalysis); [red team 8/8 rejected](https://github.com/cainstudio/cain-42-verifier-redteam); [one-command reproduce](https://github.com/cainstudio/cain-42-reproduce) | Record-level; engines withheld |
| 6 | Memory cannot authorize an action | **BACKED — sealed + tested** | `e380m-shared-memory-2026-11-26`, `e391m-quorum-sealed-memory-2026-11-26`; [AETHER-33](https://github.com/cainstudio/cain-42-aether33-memory) | Single-process SQLite; no external memory benchmark |
| 7 | Memory sanitizer detects prompt injections | **BACKED — external benchmark** | [cain-42-benchmark-memory-sanitizer](https://github.com/cainstudio/cain-42-benchmark-memory-sanitizer): held-out **recall 0.333, precision 1.000, FPR 0.000** on deepset/prompt-injections (Apache-2.0) | Heuristic; misses two-thirds; one dataset |
| 8 | Trust kernel is fast and fail-closed | **BACKED — recorded** | [cain-42-benchmark-trust-kernel](https://github.com/cainstudio/cain-42-benchmark-trust-kernel): 1,800 evals, p50 33.5 ms, 46,800 checks, 0 must-block allowed, **benign reads denied 279/300** | CPython, one host; false-denial cost published |
| 9 | Safety properties are formally checked | **BACKED — bounded** | [cain-42-formal-verification](https://github.com/cainstudio/cain-42-formal-verification): 2 bounded `VALID`, 3 runs incomplete at 900 s (`is_proof: false`) | Bounded models, not proofs about Python |
| 10 | Level-1 inheritance improves a search | **BACKED — sealed** | [study-prs](https://github.com/cainstudio/cain-42-study-prs): **+0.300/+0.313** vs frozen | Constructed domain; random-control underpowered |
| 11 | CAIN is unranked on METR's time horizon | **BACKED — explicit negative** | `e123-metr-time-horizon-comparison-2026-11-20` in [the atlas](https://github.com/cainstudio/cain-42-rsi-evidence/tree/main/bundles/e123-metr-time-horizon-comparison-2026-11-20) | No suite run, no human-timed tasks |
| 12 | External review is absent | **BACKED — ledger** | [cain-42-external-review-ledger](https://github.com/cainstudio/cain-42-external-review-ledger): **0 attestations** | — |
| 13 | No certification or audit | **BACKED — public statement** | [cain-42-honesty-and-claims](https://github.com/cainstudio/cain-42-honesty-and-claims) | No SOC 2, ISO 42001, HIPAA, FedRAMP |
| 14 | Small revenue and customers | **FOUNDER-ATTESTED** | Founder attestation (single-digit customers, double-digit dollars) | Not ARR; not independently verified |
| 15 | “AGI–RSI superorganism” in the strong sense | **NOT ESTABLISHED** | E155 negative; E356 supports only governed collective correctness under Byzantine error | — |

## Adjacent evidence that this comparison does **not** use

- **No ARC-AGI / METR / SWE-bench / τ²-bench score** exists for CAIN, so none is compared.
- **No customer workload** has been run; the real-workload bundles use this host's traffic and public packages.
- **No third-party audit** exists; the "audit" bundles are self-audits.

If a future page compares CAIN to a frontier lab on intelligence, it is not supported by this map.
