# The landscape, side by side

**Access date: 2026-12-04.** Public documentation only. "Not documented" means we could not find it publicly — not that the vendor lacks it. Every external row has a source in [SOURCES.json](SOURCES.json).

CAIN's own column is limited to what a sealed bundle, a repository verifier or a recorded test run backs. See [EVIDENCE_MAP.md](EVIDENCE_MAP.md).

---

## 0. The honest scorecard

| Dimension | Best public option (documented) | CAIN-42 | Who is ahead |
|---|---|---|---|
| MCP routing, catalog, OAuth/OIDC | agentgateway, ToolHive, Kong AI Gateway | No catalog; no OAuth/OIDC; default-deny allowlist | **Them** |
| Per-tool / per-argument policy | agentgateway (CEL), ToolHive (Cedar) | Scope and parameter checks inside the action evaluation; no policy language | **Them** |
| Container isolation & supply chain | Docker MCP Gateway, ToolHive | Process/loopback boundary; sandboxing exists but is not the gateway | **Them** |
| Single-use permit per action, resource-side | Not documented as a standard in the MCP gateway category | JIT capability, single-use, bound to action + params, enforced at the boundary | **CAIN (niche)** |
| Offline-verifiable per-action governance receipt | Sigstore/in-toto cover artifacts; not per-action governance receipts | Ed25519 + SHA-256 chain + Merkle + numbered seal + offline verifier | **CAIN (niche)** |
| Byzantine-notarized evidence | General BFT ledgers (CometBFT, HotStuff, Fabric) | 3-of-4 PBFT notarization of evidence heads | **Them on maturity, CAIN on fit** |
| Governed shared memory with no authority | Mem0/Zep/Letta/Cognee have memory + partial governance | Signed, chained, tenant-scoped, authority firewall, key erasure | **Them on scale; CAIN on authority model** |
| External intelligence benchmarks | ARC-AGI-2/3, METR, SWE-bench, τ²-bench | **None.** E123: unranked, METR suite not run | **Them, decisively** |
| Enterprise identity (OIDC/SCIM/SSO) | Zenity, Noma, Pillar, Kong, ToolHive | Not implemented | **Them** |
| Scale and multi-tenancy | Managed platforms, thousands of agents | 4 validators, single host, SQLite memory | **Them** |
| Compliance certifications | Zep (SOC 2 Type II, HIPAA, GDPR); IBM (FedRAMP); OneTrust (SOC 2, ISO 27001) | **None** — no SOC 2, no ISO 42001, no HIPAA | **Them** |
| Third-party audit / external review | Large vendors publish audits; labs publish evals | **0 external attestations** | **Them** |
| Price transparency | IBM publishes a price list; most do not | Public price proposals in the catalogue | **CAIN (marginal)** |

**Read the scorecard as a buyer would:** if you need a production MCP gateway, an agent-security platform, a governance suite or a memory service, the public options are more complete. CAIN is a candidate only when the requirement is *a vendor-independent, offline-checkable record of why an action was allowed* — and then only as a pilot, not as a certified control.

---

## 1. MCP gateways and agent gateways

The category is crowded and has matured fast. Public documentation shows:

| Capability | agentgateway | Docker MCP Gateway | ToolHive | Kong AI Gateway | CAIN MCPGate |
|---|---|---|---|---|---|
| Per-tool authorization | Yes — CEL expressions, per caller | No per-tool RBAC documented | Yes — Cedar policy, OIDC | Yes — tool ACL, default deny | Yes — allowlist, default deny |
| Authentication | JWT, API keys, MCP OAuth | Docker secrets; no users/groups | OIDC | OAuth2, JWT | Local identity; **no OIDC/OAuth** |
| Argument-level policy | CEL can see request context; one comparison says MCP rules cannot see arguments | Not documented | Cedar can | Policy plugins | Parameter checks inside the action evaluation |
| Container isolation | No (data plane) | Yes — one container per server, signed images | Yes — one container per server | No | No (process boundary) |
| Catalog / registry | Aggregation | 300+ server catalog | Registry + portal | REST→MCP | No catalog |
| Observability | OpenTelemetry, Prometheus | Logs/tracing | Audit log | Enterprise plugins | Signed receipts; no OTel exporter |
| Single-use action permit | Not documented | Not documented | Not documented | Not documented | **Yes — JIT capability, single-use** |
| Offline evidence verifier | Not documented | Not documented | Not documented | Not documented | **Yes — imports no CAIN code** |
| Licence / maturity | Apache 2.0, Linux Foundation | Open source + commercial governance | Apache-2.0 core + enterprise | Commercial, Kong 3.12+ | Proprietary; research-grade |

**Verdict:** CAIN loses on identity, policy language, isolation, catalog, ecosystem and maturity. It has one capability the public gateway docs do not describe: **a single-use permit per action, plus a receipt a third party can verify offline**. That is a narrow, real differentiator — not a gateway replacement.

---

## 2. Agent runtime security

Public comparisons group the market into posture/discovery (Zenity, Microsoft Agent 365, Noma, Straiker), suites (Prisma AIRS, Prompt Security, Lakera, HiddenLayer), gateways (Kong, Portkey, LiteLLM, Runlayer, Lasso) and in-process runtime (Datadog AI Guard, Guardrails AI, Promptfoo).

| Capability | Zenity | Noma | Pillar | Lakera / Check Point | CAIN |
|---|---|---|---|---|---|
| Agent discovery / inventory | Strong — SaaS, low-code, coding agents | Broad | Self-hosted inspection | Content-focused | **No** |
| Runtime blocking before execution | Yes — Runtime Boundaries | Yes, per detector | Yes, guardrails | API verdict; code acts | Yes — at the tool boundary |
| Session / multi-step reasoning | Partial | Yes | Yes | Limited (per call) | Trajectory engine (constructive) |
| Red teaming → policy loop | Yes | Yes | Strong | Gandalf research | Adversarial lab (constructive) |
| Endpoint / laptop coverage | Yes | Yes | No | No | **No** |
| MCP / tool-call coverage | Yes | Yes | Yes | Early access | Yes |
| Offline-verifiable per-action record | Not documented | Not documented | Not documented | Not documented | **Yes** |
| Enterprise certifications | Not documented here | Not documented here | Not documented here | Vendor-dependent | **None** |

**Verdict:** CAIN is a component, not a platform. It has no discovery, no endpoint agent, no SaaS coverage, no IdP integration. Its differentiator is the evidence object, not the coverage map.

---

## 3. AI governance and evidence platforms

| Capability | IBM watsonx.governance | Credo AI | Holistic AI | OneTrust | CAIN |
|---|---|---|---|---|---|
| Model/use-case inventory | Yes | Yes | Yes | Yes | **No** |
| Regulatory packs (EU AI Act, ISO 42001, NIST RMF) | Yes | Yes | Yes | Yes | **No** — controls mapped, not certified |
| Bias / fairness / drift / explainability | Yes | Partial | Yes | Partial | **No** |
| LLM evaluation and monitoring | Yes | Partial | Yes | Partial | **No** |
| Policy workflow / approvals | Yes | Yes | Yes | Yes | Mission + approval receipts |
| Audit evidence export | Yes | Yes | Yes | Yes | **Signed bundle + offline verifier** |
| Runtime guardrails | Partial | No | Partial | Yes | Yes (boundary) |
| Public pricing | Yes | Not documented | Not documented | Not documented | Proposals public |
| Certifications | FedRAMP documented | SOC 2 coverage claimed | SOC 2 claimed | SOC 2, ISO 27001 | **None** |

**Verdict:** CAIN is not a governance suite. What it adds is a *portable evidence artifact*: a signed bundle with a verifier that does not need CAIN. A governance platform records that a control exists; CAIN tries to prove that a specific action was authorized and what happened. The two are complementary — and CAIN is far behind on the workflow, inventory and regulatory content.

---

## 4. Agent memory

| Capability | Mem0 | Zep / Graphiti | Letta | Cognee | CAIN AETHER-33 |
|---|---|---|---|---|---|
| Retrieval | Vector + graph (managed) | Bitemporal knowledge graph | Agent-managed tiers | Graph + vector | Deterministic BM25 (lexical) |
| Vendor-reported benchmark | 92.5% LoCoMo, 94.4% LongMemEval (vendor) | 63.8% LongMemEval in one direct comparison | Not comparable | Not comparable | **No external memory benchmark** |
| Governance | Managed platform adds controls; open SDK less | SOC 2 Type II, HIPAA, GDPR on Zep Cloud | Runtime-level | Portable | Signed chain, tenant isolation, authority firewall |
| Scale | Managed, production | Managed graph DB | Production runtime | Production | Single process, SQLite |
| Authority from memory | Not applicable as a formal rule | Not applicable | Not applicable | Not applicable | **Every hit `grants_authority:false`** (tested) |
| Encryption at rest | Managed | Managed | Deployment-dependent | Deployment-dependent | AES-256-GCM fields + key erasure (opt-in) |
| Verifiable deletion | Policy-dependent | Policy-dependent | Policy-dependent | Policy-dependent | Key destruction + attestation (E392-M) |

**Verdict:** CAIN is not a memory product. It has no vector scale, no managed service, no benchmark parity. Its one distinctive rule is that memory can never authorize an action — enforced and tested, not just documented.

---

## 5. Recursive self-improvement research

This is where the gap is largest, and where honesty matters most.

| Result | Public evidence | CAIN |
|---|---|---|
| Darwin Gödel Machine | SWE-bench **20.0% → 50.0%**, Polyglot **14.2% → 30.7%**, ~80 generations, code open-sourced (Sakana/UBC) | No SWE-bench result |
| AlphaEvolve | Kernel tiling heuristic **~23% average speedup**, **1%** cut in Gemini training time (DeepMind) | No production kernel result |
| AIDE² | **7 successive improvements in an 8-day autonomous run**, transfer to 4 held-out benchmarks (2026) | Constructed microcosms only |
| Anthropic automated alignment researchers | Recovered **97%** of a performance gap vs **23%** for two humans (reported 2026) | No comparable study |
| METR time horizon | ~**40 h** at 50% for the frontier (Nov 2026), doubling ~3.6 months; estimates above **16 h unreliable**; 80% horizon far lower | **Unranked**; suite not run (E123) |
| ARC-AGI-2 / 3 | ARC-AGI-2 ~**95.8%** at the frontier; ARC-AGI-3 **<5%** | Not run |
| SWE-bench Verified | Top official ~**79.2%**; independent bash-only runs higher; agent scaffolds 45–72% | Not run |

**Verdict:** CAIN has **no standing** on general RSI benchmarks. Its RSI results are bounded, constructed and preregistered; the strongest is decision-grade level-1 inheritance (PRS-1 **+0.300/+0.313**), and the line's own audit says 80% of its contrasts were underpowered. Any comparison that implies CAIN is competitive with DGM, AlphaEvolve or a frontier lab on general capability is false.

**What CAIN does differently in RSI:** it publishes the evaluator audit and the proxy-gaming evidence (SIA-19V, SIA-20M, RSD-1) — the part the field identifies as the bottleneck. A 2026 study found **73.8%** of KernelBench optimizations by self-improving agents showed proxy gains without real gains; METR found cheating inflated one model's horizon from ~11 h to >270 h. CAIN's contribution is not a higher score; it is a record that tries to make the scorer's independence checkable.

---

## 6. Byzantine trust fabrics

| Property | CometBFT / Tendermint | HotStuff family | Hyperledger Fabric | CAIN trust fabric |
|---|---|---|---|---|
| Fault tolerance | 1/3 Byzantine | 1/3 Byzantine | Permissioned; **CFT by default** (Raft), BFT pluggable | 1/3 (N=4, f=1, Q=3) |
| Finality | Deterministic, ~1–3 s | Deterministic, ~2–4 s | Configurable | Deterministic (vendor cluster) |
| Communication | O(n²) | O(n) | Pluggable | O(n²), small n |
| Throughput | ~10k TPS documented | 100k+ theoretical | High (CFT) | Not benchmarked publicly |
| Production maturity | Very high (Cosmos) | High (Aptos/Sui lineage) | Very high (enterprise) | **Research-grade; 3 clusters; two disclosed safety incidents; mr-03 quarantined** |
| What it notarizes | Blocks / transactions | Blocks / transactions | Ledger state | **Governance evidence heads** |
| Offline verifier for a receipt | Ecosystem tools | Ecosystem tools | Chaincode/SDK | **Per-bundle verifier that imports no CAIN code** |
| Operator independence | Public validator sets | Public/consortium | Consortium | **Vendor-operated, one admin domain** |

**Verdict:** CAIN's fabric is a small application of well-understood BFT, not a competitor to CometBFT or Fabric on scale, maturity or independence. Its differentiated use is notarizing *governance evidence*, not general state.

---

## 7. Where CAIN genuinely adds something

Only three claims survive a hostile reading, and each is narrow:

1. **A single-use permit bound to one action, enforced on the resource side.** Documented MCP gateways describe access policy; they do not describe a per-action, single-use capability that the resource itself verifies and consumes. CAIN's boundary does (E102 adversarial boundary evidence: 27/27 cases, 0 unauthorized effects; 0 effects after a kill order).
2. **An evidence object a third party can verify without the vendor.** Per-bundle verifier, Merkle root, numbered OMEGA seal, 18 clean-room verifiers, and a corpus manifest. The caveat: engines are withheld, so this is *record-level*, not a re-execution of the science.
3. **A memory that cannot authorize.** Tested, not asserted: every hit carries `grants_authority:false`, and memory-only authority requests are refused. Memory products govern access; they do not usually make this a formal, tested rule.

Everything else — coverage, identity, scale, certifications, external benchmarks, ecosystem — belongs to the competitors on the public record.

---

## 8. What CAIN must not claim

- It is **not** an ARC-AGI, METR, SWE-bench or τ²-bench competitor. It has no score.
- It is **not** a production MCP gateway, agent-security platform, governance suite or memory service.
- It is **not** SOC 2, ISO 42001, HIPAA or FedRAMP. Controls are mapped and self-assessed; no certification exists.
- It is **not** independently audited. External attestations: **0**.
- It is **not** a public or multi-operator BFT network. Validators are vendor-operated in one administrative domain.
- It does **not** make an unauthorized action authorized through consensus. Consensus notarizes; it never authorizes.
- It is **not** AGI, and RSI is **experimental**.
