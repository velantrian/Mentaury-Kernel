# 🪁 Mentaury-Kernel

## 👋 Purpose in 30 seconds

> 🪁 **A specification for safely composing Native Kernel and Mentaury Soul without transferring authority by accident.**
>
> **Why:** Sharing information across components can strip its provenance, uncertainty or attribution. Mentaury-Kernel defines what must remain explicit at that boundary.
>
> **Example:** An interpretation passed from one component must not silently become another component's verified belief or autobiographical memory.
>
> **Scope:** Architecture/specification and bounded conformance work; no joint cognition runtime is claimed.


> **Technology-neutral composition specification for safe semantic interoperability between 🧬 Velantrim Native Kernel and 🌀 Mentaury Soul.**

Mentaury-Kernel defines **composition rules**, not a third cognition system. Its purpose is to preserve meaning, provenance, uncertainty, scope, declared loss, identity attribution, and authority boundaries when information crosses independently governed domains.

[🇷🇺 Русская версия](README.ru.md)

## 📌 Status

- **Document envelope:** `DRAFT v0.2.4 · DOCUMENT_RECONCILIATION_ONLY`
- **Semantic architecture baseline:** `v0.2.3`
- **Repository stage:** `SPECIFICATION_BOOTSTRAP_ONLY`
- **Architecture:** `ARCHITECTURE_ONLY · TECHNOLOGY_NEUTRAL`
- **Runtime code:** `NONE`
- **Executable conformance:** `CAPABILITYPORT PROFILE V0 · IMPLEMENTED ON main · PROFILE STATUS DRAFT`
- **Cognition runtime:** `NONE`
- **Truth / identity / action authority:** `NONE`
- **Production authority:** `NONE`

`v0.2.4 ≠ new semantic Canon`

### 🧭 Documentation authority

The domain-scoped model [MK-DOC-AUTH-01 v0.1](docs/DOCUMENTATION_AUTHORITY.md) is active: [explicit Owner ratification](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252819348), PR #26 merged, and [Notion reconciliation verified](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252886881). It supersedes the transitional NOTION-FIRST rule for documentation governance only.

Notion holds owner-approved semantic intent and conceptual architecture; GitHub holds repository facts and explicitly ratified, versioned engineering specifications within their scope. Neither a merge nor a passing CI run makes a new semantic rule Canon. If sources diverge, preserve both, record the conflict, and withhold the disputed interpretation pending explicit owner resolution.

## 🧭 Core boundary

```text
🧬 Velantrim Native Kernel
        │
        │ versioned meaning / continuity material
        ▼
🌉 Semantic Continuity Port
        │
        ▼
🌀 Mentaury Soul

🪁 Mentaury-Kernel
= composition invariants
≠ cognition
≠ truth authority
≠ identity authority
≠ runtime coordinator
```

### Core laws

```text
COMPOSITION ≠ COGNITION
INTEGRATION ≠ AUTHORITY TRANSFER
REPRESENTATION ≠ REALITY / TRUTH
TRANSPORT SUCCESS ≠ SEMANTIC APPROVAL
DELIVERED ≠ TRUE ≠ IDENTITY_ADMITTED
SHARED HISTORY ≠ SAME CURRENT IDENTITY
RECORD MERGE ≠ IDENTITY MERGE
SOURCE UPDATE ≠ AUTOMATIC COMPOSITION UPDATE
```

## ⚖️ Ownership

| Domain | Owns | Does not own |
|---|---|---|
| 🧬 **Velantrim Native Kernel** | epistemic-history semantics: provenance, uncertainty, accountable revision / retention / loss | cognition, identity admission, consent, relationship truth |
| 🌀 **Mentaury Soul** | cognition-domain and identity-domain semantics | rewriting upstream provenance or automatically promoting claims to truth |
| 🌉 **Continuity Port** | transport, version / compatibility checks, structural validation, declared loss, bounded receipts | truth, identity, consent, action decisions |
| 🪁 **Mentaury-Kernel** | composition invariants, authority boundaries, cross-system threat model, conformance specification | internal algorithms, superior authority, runtime coordination |
| 🏛️ **Governance** | bounded authorization / admission procedures in the owning project | automatic truth or identity-content authority |

## 🧬 Technology neutrality

Mentaury-Kernel is intentionally **not coupled** to a specific implementation substrate.

It does not require or canonize:

- a particular LLM or model family;
- prompts or context-window mechanics;
- embeddings or vector databases;
- graph databases;
- RAG;
- a programming language;
- a specific storage engine;
- a specific agent framework;
- a particular device or operating environment.

A future implementation may use such technologies, but they remain **implementation profiles**, not Mentaury-Kernel Canon.

## 🚫 Non-goals

Mentaury-Kernel is **not**:

- a third production runtime;
- a Cognition Engine;
- an Identity Engine;
- a Truth Gate;
- an autonomous loop or scheduler;
- a database or graph architecture;
- a mirror of live GitHub / CI status of adjacent projects;
- a claim of consciousness, life, sentience, or AGI.

## 🔬 Inclusion discipline

A new invariant belongs here only when all of the following are true:

1. it concerns **cross-domain composition**;
2. there is a concrete semantic, authority, provenance, scope, or loss failure without it;
3. existing invariants do not already cover that failure;
4. the rule can be expressed as a minimal technology-neutral boundary;
5. it does not describe internal cognition of Mentaury Soul or internal epistemic-history mechanics of Native Kernel.

```text
ARCHITECTURAL FIT ≠ ARCHITECTURAL NECESSITY
IMPORTANT IDEA ≠ MENTAURY-KERNEL RESPONSIBILITY
```

## 📚 Repository map

```text
README.md
README.ru.md

docs/
├── AI_CONTEXT.md
├── CURRENT_STATUS.md
├── DOCUMENTATION_AUTHORITY.md
├── AUDIT_AND_FUTURE_WORK.md
├── GITHUB_GOVERNANCE_RUNBOOK.md
├── FOUNDER_ORIGIN_AND_LINEAGE.md
├── ARCHITECTURE.md
├── PROVENANCE_MATRIX.md
├── COMPOSITION_INVARIANTS.md
├── THREAT_MODEL.md
├── CONFORMANCE_SCENARIOS.md
├── NEUTRALITY_TEST_SCENARIO.md
├── research/README.md
├── research/EITI_COMPOSITION_RESEARCH_INPUT.md
├── research/HISTORY_PROVENANCE_BOUNDARY_REFINEMENT_2026_09_18.md
├── spec/CAPABILITY_PORT_V0_1.md
└── spec/CAPABILITY_PORT_EXECUTABLE_PROFILE_V0.md

conformance/          # bounded validators; no runtime execution
tests/                # deterministic conformance tests
.github/workflows/    # exact-revision conformance CI

.github/
└── pull_request_template.md
```

For AI/contributor navigation, start with [`docs/AI_CONTEXT.md`](docs/AI_CONTEXT.md). The future-work ledger is an orientation surface only and does not authorize implementation.

## 🚦 Current engineering boundary

This repository is being bootstrapped as a **specification repository**. Documentation, conformance definitions, provenance records, and governance boundaries may be added first.

No runtime implementation, wire protocol, database choice, model integration, executable autonomy, or production authorization is implied by repository creation.

See [`docs/CURRENT_STATUS.md`](docs/CURRENT_STATUS.md) before proposing changes.

---

### 🏁 North Star

> Mentaury-Kernel does not create intelligence, identity, or truth. It defines conditions under which independently governed systems can exchange meaning without silently losing provenance, uncertainty, semantic distinctions, or authority boundaries.

## License

Original code, specifications, and published documentation in this repository are licensed under the [Apache License 2.0](LICENSE) (`Apache-2.0`), to the extent the project holds the rights to license them. Third-party material retains its applicable rights and notices. This license does not extend to external linked works, private research documents, or other repositories. It does not grant trademark rights beyond the terms of the license, or establish semantic Canon or runtime authority.

Owner decision: [Issue #2](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252527572).
