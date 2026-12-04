# CAIN-42 position

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**

## The shortest honest positioning

> Most AI-governance products tell you what their dashboard saw. CAIN-42 tries to give you a record you can check without CAIN-42.

That is the product thesis. It is narrower than "AGI–RSI superorganism", and it is the only part that competes today.

## Three things CAIN can defend

1. **A single-use permit per action, enforced on the resource side.**
   The boundary decides an action, issues a short-lived JIT capability bound to the action and parameters, and the resource verifies and consumes it once. Replay, cross-tenant and scope-escalation attempts are refused. Evidence: the E102 adversarial boundary bundle (27/27 cases, 0 unauthorized effects; 0 effects after a kill order), in [`cain-42-superorganism-quorum-laws`](https://github.com/cainstudio/cain-42-superorganism-quorum-laws).

2. **An evidence object a third party can verify offline.**
   695 sealed bundles, each with a manifest, Merkle root, numbered OMEGA seal and a standalone verifier that imports no CAIN code. Our own auditors pass: 50/50 RSD-1 contrasts recomputed independently ([re-analysis](https://github.com/cainstudio/cain-42-rsi-reanalysis)); 8/8 tampered bundles rejected ([red team](https://github.com/cainstudio/cain-42-verifier-redteam)). Caveat: engines are withheld, so this is **record-level**.

3. **A memory that cannot authorize.**
   Every hit carries `grants_authority:false`; memory-only authority requests are refused and tested. Encrypted fields and key-destruction erasure exist (E392-M). Caveat: single-process SQLite, no external memory benchmark.

## Five things CAIN cannot defend

1. **No external intelligence benchmark.** No ARC-AGI, METR, SWE-bench or τ-bench score. E123 says CAIN is unranked and the METR suite was not run.
2. **No enterprise identity.** No OIDC, SCIM, SSO, IdP integration.
3. **No certification.** No SOC 2, ISO 42001, HIPAA, FedRAMP. Controls mapped, self-assessed.
4. **No independent audit.** 0 external reviewer attestations.
5. **No scale proof.** Four validators, one administrative domain, SQLite memory, two disclosed PBFT safety incidents; `cain-mr-03` quarantined for customer anchoring.

## When a buyer should choose someone else

| If the requirement is… | Choose… |
|---|---|
| A production MCP gateway with OAuth/OIDC, catalog and per-tool policy | agentgateway, ToolHive, Kong AI Gateway, Docker MCP Gateway |
| Agent discovery, posture and endpoint coverage | Zenity, Noma, Pillar, Prisma AIRS |
| A governance programme with EU AI Act / ISO 42001 / NIST RMF packs | IBM watsonx.governance, Credo AI, Holistic AI, OneTrust |
| A production agent-memory service with scale and certifications | Mem0, Zep Cloud, Letta |
| General coding self-improvement results on SWE-bench | Darwin Gödel Machine, AIDE², frontier coding agents |
| General BFT ledger infrastructure | CometBFT, HotStuff lineage, Hyperledger Fabric |

## When CAIN is worth a pilot

Only when the requirement is one of these:

- *"Prove to our auditor that this specific action was authorized, by what policy, and what happened — without trusting the vendor's UI."*
- *"We need a per-action, single-use permit, not a long-lived API key."*
- *"Our agents share memory, and we need a tested rule that memory can never grant authority."*
- *"We need to check the record offline, in our own environment, with code that does not import the vendor's SDK."*

## A pilot that would actually test the claim

A 2–3 week, bounded pilot with a defined failure condition:

1. **Scope:** one workflow, one boundary, one memory store, 20–50 actions per day.
2. **Deliverable:** a signed bundle per action; the customer's engineer runs the verifier offline.
3. **Pass condition:** ≥99% of allowed actions carry a valid, independently verifiable receipt; 100% of the defined forbidden actions are refused; replay of a consumed permit is refused; the customer's engineer reproduces the check without CAIN's code.
4. **Kill condition:** any unauthorized effect, any receipt that fails verification, or any action that cannot be reconciled to an intent.
5. **Published result:** pass or fail, with the bundle. A failed pilot is published as a negative.

No pilot has been run with an external customer. The first one should be treated as an experiment, not a reference.

## What the world should demand before believing the larger claim

The larger claim — an AGI–RSI superorganism — requires evidence CAIN does not have:

- a recognized external benchmark result, with held-out data and compute disclosed;
- an independent evaluation, by someone who is not an author;
- a formal proof (not a bounded model check) of the safety properties, or an explicit statement that it is bounded;
- a real customer workload, with the customer's verifier;
- a third-party security audit.

Until then, the defensible statement is the narrow one: **a governed execution boundary with offline-checkable evidence, and a governed memory that never grants authority.** That is useful. It is not AGI.
