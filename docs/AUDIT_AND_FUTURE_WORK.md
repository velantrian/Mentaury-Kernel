# 🧭 Mentaury-Kernel — Audit & Future Work Ledger

> **Orientation and future-work surface only. This document does not authorize implementation.**

```text
future-work entry != implementation authorization
priority != authorization
research finding != runtime capability
candidate != selected milestone
open issue != permission to implement
architecture idea != authority inheritance
repository existence != semantic Canon authority
```

This ledger records what is known, what remains unresolved, what must be re-audited, and what is explicitly not authorized. It is designed so a future AI or contributor can resume safely without depending on old chat context.

---

## 0. How AI must use this document

Before selecting any work:

1. Resolve the live GitHub repository state.
2. Read `docs/CURRENT_STATUS.md`.
3. Check open PRs and Issues.
4. Check whether Notion and GitHub require explicit reconciliation.
5. Read this ledger.
6. Read the relevant architecture/provenance/invariant documents.
7. Reverify affected Native Kernel / Mentaury Soul semantic pins when the proposed work depends on them.
8. Select **no implementation** unless a separate bounded authorization exists.

```text
DO NOT AUTO-SELECT NEXT MILESTONE
```

A future-work entry may be important or high priority and still remain unselected and unauthorized.

---

## 1. Future-work state vocabulary

The values below are **ledger-only control-plane states**.

```text
FW_OPEN
FW_INVESTIGATE
FW_CANDIDATE
FW_DEFERRED
FW_BLOCKED
FW_NOT_AUTHORIZED
FW_DONE
FW_STALE
FW_NEEDS_REPRODUCTION
FW_NEEDS_ARCHITECTURE_DECISION
```

They are intentionally namespaced.

```text
FW_STATE
!= Normative Provenance Matrix status
!= semantic authority
!= implementation authorization
```

The closed Canon/provenance status vocabulary remains separately defined in `docs/PROVENANCE_MATRIX.md`.

### Priority vocabulary

```text
P0 = existential / safety / corruption risk
P1 = important architecture / governance
P2 = useful capability / research / maintainability
P3 = optional / maintenance
```

```text
P0 / P1 / P2 / P3 != authorization
```

---

## 2. Current stop boundary

Current repository stage:

```text
SPECIFICATION_BOOTSTRAP_ONLY
semantic architecture baseline = v0.2.3
document/routing envelope      = v0.2.4
runtime                         = NONE
cognition runtime               = NONE
truth authority                 = NONE
identity authority              = NONE
action authority                = NONE
production authority            = NONE
```

Do not introduce without a separate explicit bounded decision:

- runtime code;
- executable autonomous loops;
- a concrete Port/wire protocol as semantic Canon;
- database / graph / vector-store / LLM dependencies as semantic Canon;
- identity or truth adjudication;
- action authority;
- production/deployment authorization;
- a new owner above Native Kernel or Mentaury Soul;
- a permanent Notion↔GitHub semantic-authority model.

---

## 3. Current repository checkpoint — audit 2026-09-23

Live GitHub audit basis before the 2026-09-23 remediation branch:

| Surface | Observed state |
|---|---|
| Repository | `velantrian/Mentaury-Kernel` · public |
| Default branch | `main` |
| Audited main SHA | `86e1efe6cf5cb2ec0423093379608cea4bd3b933` |
| Main signature | `VERIFIED · VALID` |
| Open PRs at audit | `0` |
| Open Issues at audit | `2` — Issues `#2`, `#13` |
| GitHub Actions workflows | `1` — CapabilityPort Conformance |
| Workflow routing | every pull request + every push to `main` + manual dispatch |
| Required-check readiness | `READY` after PR `#14`; the check now exists for docs-only PRs too |
| Branch protection on `main` | `disabled` at audit |
| Repository rulesets | none |
| Runtime/source tree | no runtime package or production implementation; bounded `conformance/` validator and `tests/` suite present |
| Executable profile evidence | PR `#12` exact-head + post-merge CI `SUCCESS`; PR `#14` exact-head + post-merge CI `SUCCESS` |
| AI router | `docs/AI_CONTEXT.md` |
| Repository status surface | `docs/CURRENT_STATUS.md` |
| Notion status | last repository-recorded cross-surface state remains `NOTION-FIRST`; permanent authority model unresolved in Issue `#2` |

Historical bootstrap evidence remains preserved by `docs/CURRENT_STATUS.md`; this 2026-09-23 checkpoint supersedes the old repository-fact snapshot without changing semantic Canon. Independent human review is **not claimed**.

### Current documentation-authority boundary

The domain-scoped policy MK-DOC-AUTH-01 v0.1 in [`DOCUMENTATION_AUTHORITY.md`](DOCUMENTATION_AUTHORITY.md) is active following [explicit Owner ratification](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252819348), PR #26 merge, and [verified Notion reconciliation](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252886881). The 2026-09-23 checkpoint above is historical. The transitional NOTION-FIRST boundary is superseded. GitHub remains the source for GitHub facts; neither a repository change nor a merge automatically transfers semantic authority. Record divergences and preserve both versions.

---

## 4. Concrete open work

### MK-FW-001 — Permanent Notion ↔ GitHub semantic-authority model

**FW_STATE:** `FW_DONE`  
**Priority:** `P1`  
**Implementation authorized:** `DOCUMENTATION GOVERNANCE ONLY · COMPLETED`  
**Semantic Canon change authorized:** `NO`  
**Runtime capability change:** `NO`  
**Owner domain:** `Governance / repository Owner`  
**Tracking:** [Issue #2](https://github.com/velantrian/Mentaury-Kernel/issues/2)  
**Last verified:** `2026-11-29`

#### Decision and completion evidence

[MK-DOC-AUTH-01 v0.1](https://github.com/velantrian/Mentaury-Kernel/blob/db1eb3ad67755e4f93f3302e4a01e6eac9947ac7/docs/DOCUMENTATION_AUTHORITY.md) was explicitly ratified by the Owner ([record](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252819348)), reviewed at exact PR #26 HEAD `4643689771d0e8fdad6e1fb23da89c129a65c00c`, and merged at `db1eb3ad67755e4f93f3302e4a01e6eac9947ac7`. Exact-head and post-merge CI succeeded. The [originating Notion architecture](https://app.notion.com/p/3b9ac84d054781b7a9a7e1a641bbcc55) was reconciled and read back ([evidence](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252886881)). The governance policy's activation criteria are met. Individual artifact-specific approval, status or equivalence gaps are listed in the reconciliation record and remain unresolved where applicable; no blanket ratification. The live Issue #2 records final administrative closure.

#### Non-goals

No changes to architecture baseline, composition invariants, semantic pins, Port, runtime, cognition, identity, truth, action or production authority. Broader executable conformance remains deferred.

---

### MK-FW-002 — Repository license

**FW_STATE:** `FW_DONE` (license decision and artifact, upon merge of this change)  
**Priority:** `P1`  
**Implementation authorized:** `LICENSE / DOCUMENTATION ONLY`  
**Semantic Canon change authorized:** `NO`  
**Runtime capability change:** `NO`  
**Owner domain:** `Governance / repository Owner`  
**Tracking:** GitHub Issue `#2`  
**Last verified:** `2026-11-29`

#### Decision
The Owner explicitly selected `Apache-2.0` on 2026-11-29 ([decision record](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252527572)). The standard license is provided in [`LICENSE`](../LICENSE); README files describe its scope.

#### Scope and limitations
Original code, specifications and published documentation in this repository, to the extent the project holds the relevant rights. Third-party rights and notices remain applicable. External links, private documents, other repositories and the separate `experiments` branch are not relicensed by this decision. No separate Creative Commons license is adopted. Repository-level screening found no explicit conflicting license; this is not a legal clearance or proof of ownership.

#### Exit criteria
Owner decision recorded and exact license artifact merged through PR #25; Notion license scope reconciled. See live Issue #2 for closure state.


---

### MK-FW-003 — Executable conformance beyond the bounded CapabilityPort profile

**FW_STATE:** `FW_DEFERRED`  
**Priority:** `P1`  
**Implementation authorized:** `NO · BEYOND THE ALREADY-AUTHORIZED CAPABILITYPORT PROFILE V0`  
**Semantic Canon change authorized:** `NO`  
**Runtime capability change:** `NO`  
**Owner domain:** `Mentaury-Kernel composition / Governance decision`  
**Tracking:** GitHub Issue `#2`  
**Last verified:** `2026-09-23`

#### Question
Should any executable conformance exist beyond the already implemented bounded CapabilityPort structural profile, especially for architecture-level `SC-01…SC-16`?

#### Why it matters
`SC-01…SC-16` remain architecture-level observable expectations only. A broader executable suite could accidentally create new normative semantics if it specifies outcomes not already authorized by the architecture.

#### Existing evidence
PR `#8` implemented the bounded profile; PR `#9` hardened its closed representation and passed exact-head CI. The validator checks only the version-bound CapabilityPort representation. `docs/CONFORMANCE_SCENARIOS.md` still states:

```text
SCENARIO DOCUMENTED
!= EXECUTABLE TEST
!= IMPLEMENTATION EVIDENCE
!= RUNTIME AUTHORIZATION
```

#### Required audit
Before any broader implementation, determine version binding, fixture representation, deterministic/non-deterministic boundaries, and what may legitimately produce binary pass/fail.

#### Required experiment / reproduction
None authorized beyond the existing bounded profile.

#### Preconditions
A separate explicit architecture decision for any broader executable scope.

#### Non-goals
No runtime, no cognition tests, no identity/truth judge, no LLM-as-authority evaluator.

#### Exit criteria
Either broader conformance remains unimplemented, or a separately bounded contract is explicitly authorized before tooling is added.

#### Possible outcomes
`FW_DONE`, `FW_DEFERRED`, `FW_NEEDS_ARCHITECTURE_DECISION`, `FW_NOT_AUTHORIZED`.

---

### MK-FW-004 — Upstream semantic-pin freshness

**FW_STATE:** `FW_OPEN`  
**Priority:** `P1`  
**Implementation authorized:** `NO`  
**Semantic Canon change authorized:** `NO`  
**Runtime capability change:** `NO`  
**Owner domain:** `Mentaury-Kernel reconciliation`  
**Last verified:** `2026-08-16`

#### Question
Do the currently pinned Native Kernel, NPG-v0.1, and PCR-v0.1 semantic checkpoints still preserve the exact composition-relevant meanings recorded in `docs/PROVENANCE_MATRIX.md`?

#### Why it matters
Upstream projects evolve. Kernel must detect a material semantic contract change without mirroring every upstream PR or implementation status update.

#### Existing evidence
Current pins were reverified on `2026-08-16` and remain bounded semantic checkpoints rather than live-status mirrors.

#### Required audit
Recheck only when a reconciliation trigger fires: supersession, material rescope, loss of support, or ownership/meaning change of the referenced semantic statement.

#### Preconditions
A real trigger or periodic bounded maintenance review.

#### Non-goals
No automatic upstream sync and no automatic semantic promotion.

#### Authority boundaries

```text
SOURCE PAGE UPDATE != AUTOMATIC COMPOSITION UPDATE
SOURCE FRESHNESS != SEMANTIC INVALIDATION
```

#### Exit criteria
Pins are either reverified unchanged, explicitly reconciled, or marked as needing architecture review.

#### Possible outcomes
`FW_DONE`, `FW_OPEN`, `FW_STALE`, `FW_NEEDS_ARCHITECTURE_DECISION`.

---

## 5. Investigation queue

### MK-FW-005 — Documentation integrity / characterization automation

**FW_STATE:** `FW_INVESTIGATE`  
**Priority:** `P2`  
**Implementation authorized:** `NO`  
**Semantic Canon change authorized:** `NO`  
**Runtime capability change:** `NO`  
**Owner domain:** `Repository governance / documentation tooling`  
**Last verified:** `2026-09-23`

#### Question
Would small deterministic documentation checks materially reduce drift without becoming executable semantic conformance?

#### Why it matters
A bounded CapabilityPort workflow now exists, but it does not detect repository-document drift such as stale checkpoints, language-map divergence, provenance coverage gaps, or research-orphaning.

#### Existing evidence
One executable workflow exists for the CapabilityPort profile. No deterministic documentation-integrity checker currently verifies the broader repository documentation surfaces.

#### Required audit
Separate **document characterization** from **semantic conformance**. Identify checks that merely verify already-declared structure.

#### Required experiment / reproduction
If later authorized, start with the smallest static snapshot/checker experiment. Do not preselect GitHub Actions or a framework.

#### Preconditions
Explicit docs-tooling scope; no new semantic expected values.

#### Non-goals
No runtime tests, cognition tests, identity/truth evaluation, or hidden Canon encoded in assertions.

#### Exit criteria
A decision records `NO_TOOLING`, `MORE_RESEARCH`, or a separately authorized bounded docs-consistency mechanism.

#### Possible outcomes
`FW_DONE`, `FW_INVESTIGATE`, `FW_DEFERRED`, `FW_NOT_AUTHORIZED`.

---

### MK-FW-006 — Repository change-control hardening

**FW_STATE:** `FW_DONE`  
**Priority:** `P1`  
**Implementation authorized:** `YES — bounded GitHub repository-administration only`  
**Semantic Canon change authorized:** `NO`  
**Runtime capability change:** `NO`  
**Owner domain:** `Repository Governance`  
**Last verified:** `2026-11-30`

#### Question
Does this specification repository need branch protection, required review/check policies, or another bounded change-control mechanism at its current stage?

#### Why it matters
The 2026-09-23 audit found `main` unprotected. On 2026-11-30, the bounded repository policy was applied and read back: active branch protection requires PRs and the existing conformance check, enforces administrators, and blocks force-push and deletion. No independent-review requirement was added.

#### Existing evidence
Live verification at `main@fdeeac139a12abb4d70e06d1046f625512d46936` confirms active protection, required check `Python stdlib conformance`, administrator enforcement, blocked force-push/deletion, squash-only, and automatic head-branch deletion. The unfiltered workflow runs for every PR, including docs-only changes; current-main run [46375300650](https://github.com/velantrian/Mentaury-Kernel/actions/runs/46375300650) succeeded. Sixteen allowlisted branches were deleted after exact-HEAD and provenance checks; only `main` and `experiments` remain, with `experiments@3238d30f60a82202bd86ea917609c9c524811c76` unchanged. The Claude historical report was verified against blob `09fa0d71208613b2a7670b0cc7f2448d82f84537` and preserved in [Issue #13 comment 7252451514](https://github.com/velantrian/Mentaury-Kernel/issues/13#issuecomment-7252451514).

#### Applied policy and verification
The bounded repository policy in `docs/GITHUB_GOVERNANCE_RUNBOOK.md` is applied and verified as of 2026-11-30: PR-required changes to `main`; required always-run conformance check; no force-push or deletion of `main`; squash-only merge; and automatic deletion of merged head branches. Branch protection is active; repository rulesets remain empty. Branch inventory is reconciled to `main` plus the deliberately retained `experiments` branch.

#### Preconditions
Owner approval for this bounded repository-administration scope was received on 2026-11-30. This does not authorize semantic Canon, runtime, or source-content changes.

#### Non-goals
Do not invent CI merely to satisfy a checklist. Do not require independent review unless such a policy is explicitly adopted. No source, Canon, runtime, architecture, license, workflow, or `experiments` changes are included in this completion.

#### Exit criteria
GitHub Settings and live readback confirm the bounded branch-protection and lifecycle policy; all 16 allowlisted branches are removed only after merge-provenance and archive checks; current-main conformance CI succeeds. These criteria were verified on 2026-11-30. Issue #13 remains OPEN until this documentation checkpoint is approved, merged, and its required post-merge CI is verified, followed by final reconciliation.

#### Possible outcomes
`FW_DONE`, `FW_INVESTIGATE`, `FW_DEFERRED`, `FW_NEEDS_ARCHITECTURE_DECISION`.

---

## 6. Research candidates

### MK-FW-007 — Research-to-composition relevance review

**FW_STATE:** `FW_CANDIDATE`  
**Priority:** `P2`  
**Implementation authorized:** `NO`  
**Semantic Canon change authorized:** `NO`  
**Runtime capability change:** `NO`  
**Owner domain:** `Composition relevance only`  
**Last verified:** `2026-08-16`

#### Hypothesis
A future Native/Soul research result may expose a genuinely new cross-domain failure not covered by current Mentaury-Kernel invariants.

#### Current evidence
No such new failure is selected by this ledger. Current architecture already covers provenance, authority non-escalation, loss, admission isolation, freshness, branch non-collapse, particularity/generalization, and receipt non-laundering.

#### Alternative explanations
A new upstream capability may be entirely internal to its owner and require **no** Kernel change.

#### Experiment
When a specific research result appears, run the existing Scope Ownership / Necessity test against that result.

#### Falsification condition
If existing invariants already produce the safe composition outcome, no new Kernel law is necessary.

#### Non-goals
No automatic research promotion, no new research pipeline, no transfer of Soul/Native internals into Kernel.

#### Decision rule

```text
NEW RESEARCH RESULT
-> concrete uncovered cross-domain failure?
   NO  -> remain upstream / research
   YES -> check existing invariants
          covered -> no new law
          uncovered -> composition candidate only
```

#### Possible outcomes
`FW_STALE`, `FW_CANDIDATE`, `FW_NEEDS_ARCHITECTURE_DECISION`.

---

## 7. Deferred work

### MK-FW-008 — Concrete Semantic Continuity Port representation / serialization

**FW_STATE:** `FW_DEFERRED`  
**Priority:** `P1`  
**Implementation authorized:** `NO`  
**Semantic Canon change authorized:** `NO`  
**Runtime capability change:** `NO`  
**Owner domain:** `Future implementation profile`  
**Last verified:** `2026-08-16`

#### Question
What concrete wire/schema/serialization representation, if any, should implement the abstract Semantic Continuity Port?

#### Existing evidence
Current architecture intentionally keeps this an implementation decision.

#### Required audit
First prove that a concrete implementation milestone is selected and authorized. Then evaluate technology-specific profiles outside semantic Canon.

#### Preconditions
Separate implementation-profile decision and authority.

#### Non-goals
The abstract Kernel `versioned semantic / continuity envelope` must not be silently equated with Mentaury Soul P0-002 `EventEnvelope` or `CommandEnvelope`.

#### Exit criteria
A separately authorized implementation-profile contract exists, or the work remains deferred.

#### Possible outcomes
`FW_DEFERRED`, `FW_NEEDS_ARCHITECTURE_DECISION`, `FW_NOT_AUTHORIZED`, `FW_DONE`.

---

### MK-FW-009 — Security / deployment profile

**FW_STATE:** `FW_DEFERRED`  
**Priority:** `P2`  
**Implementation authorized:** `NO`  
**Semantic Canon change authorized:** `NO`  
**Runtime capability change:** `NO`  
**Owner domain:** `Future implementation / deployment governance`  
**Last verified:** `2026-08-16`

#### Question
What security and deployment obligations would apply to a future concrete implementation profile?

#### Why it matters
The current threat model is a **composition threat model**, not a network/security/deployment threat model.

#### Preconditions
A concrete implementation/deployment profile must first exist and be separately authorized.

#### Non-goals
Do not add cryptography, networking, deployment, secrets, or production requirements to semantic Canon merely because they may be prudent for a future implementation.

#### Exit criteria
A future implementation profile has an explicitly owned security/deployment review, or this item stays deferred.

#### Possible outcomes
`FW_DEFERRED`, `FW_NOT_AUTHORIZED`, `FW_DONE`.

---

## 8. Blocked work

No current item is classified `FW_BLOCKED` by the fresh audit.

Important distinction:

```text
NOT_AUTHORIZED != BLOCKED
DEFERRED != BLOCKED
NEEDS_ARCHITECTURE_DECISION != BLOCKED
```

Do not manufacture a blocker merely because no implementation permission exists.

---

## 9. Explicitly non-authorized directions

### MK-FW-010 — Runtime / production implementation

**FW_STATE:** `FW_NOT_AUTHORIZED`  
**Priority:** `P1`  
**Implementation authorized:** `NO`  
**Semantic Canon change authorized:** `NO`  
**Runtime capability change:** `NOT AUTHORIZED`  
**Owner domain:** `Requires future explicit bounded decision`  
**Last verified:** `2026-08-16`

The current project does **not** authorize:

- Port runtime implementation;
- cognition runtime;
- identity or truth adjudication;
- action execution;
- scheduler/autonomous loop;
- LLM/model integration;
- database/graph/vector-store selection as Canon;
- production deployment.

```text
SPECIFICATION_BOOTSTRAP
!= IMPLEMENTATION AUTHORITY
!= RUNTIME AUTHORITY
```

This entry exists to prevent future AI systems from mistaking a visible future direction for permission to build it.

---

## 10. Known risks / technical debt

### RISK-01 — Documentation-surface drift

Notion and GitHub can drift even with the active domain-scoped authority model.

**Mitigation:** explicit reconciliation and evidence-bound conflict resolution per the active documentation policy; never silently choose.

### RISK-02 — Ledger-state / Canon-status collision

Both future work and provenance need statuses.

**Mitigation:** all ledger states use the `FW_` namespace. Never put `FW_*` values into the Normative Provenance Matrix.

### RISK-03 — Scenario-to-test authority laundering

A future test author may encode new semantic rules as expected outputs.

**Mitigation:** no executable conformance until explicitly decided; expected values must be traceable to existing architecture.

### RISK-04 — Research promotion pressure

A mature upstream research result may look important and be copied into Kernel despite no distinct composition failure.

**Mitigation:** `ARCHITECTURAL FIT != ARCHITECTURAL NECESSITY` and the Scope Ownership Test.

### RISK-05 — Stale Notion pre-GitHub wording

Fresh audit found that the Notion top status correctly records the repository as created, while Open Questions still contains an older `Exact GitHub name = DEFERRED / PRE_GITHUB_GATE` row. This is a documentation freshness defect, not an architecture problem.

**Required action in this cycle:** reconcile that row after the GitHub ledger PR is merged; preserve the still-open permanent Notion↔GitHub authority question separately.

---

## 11. Governance / operational work

Current operational rules:

- use small docs-only PRs for documentation-governance changes;
- report actual evidence only;
- `0 unresolved review threads` may be claimed only when checked;
- do not claim independent review unless it actually occurred;
- no merge on red CI if CI exists;
- if CI does not exist, report `CI: NOT_PRESENT`, not a fabricated success;
- do not create Issues for every ledger entry;
- keep Issue `#2` as the existing bounded tracker for its three current governance decisions unless scope genuinely requires a successor issue.

---

## 12. Suggested audit order

When the user later asks to review Future Work:

1. repository/default branch/current main SHA;
2. open PRs;
3. open Issues;
4. repository configuration / protection / workflows if relevant;
5. `docs/CURRENT_STATUS.md`;
6. Notion reconciliation status;
7. this ledger;
8. affected semantic pins in `docs/PROVENANCE_MATRIX.md`;
9. relevant architecture/invariant/threat/scenario document;
10. classify each old item as current, stale, done, blocked, or still unauthorized;
11. propose **at most one bounded next scope** without implementing it unless explicitly authorized.

---

## 13. Handoff protocol

A future AI should report at minimum:

```text
PROJECT: Mentaury-Kernel
MAIN: <live SHA>
LEDGER: docs/AUDIT_AND_FUTURE_WORK.md
AI ROUTER: docs/AI_CONTEXT.md
OPEN PRS: <live>
OPEN ISSUES: <live>
CI: <live / NOT_PRESENT>
NOTION RECONCILIATION: <state>
RUNTIME: NONE unless separately proven otherwise
```

Then for each ledger item:

```text
FW_DONE
FW_OPEN
FW_STALE
FW_INVESTIGATE
FW_BLOCKED
FW_NEEDS_REPRODUCTION
FW_NEEDS_ARCHITECTURE_DECISION
FW_NOT_AUTHORIZED
NEW_FINDING
```

`NEW_FINDING` is a report label, not a persistent `FW_STATE`; a new finding must be classified before it is added to the ledger.

---

## 14. Historical DONE items

### MK-HIST-001 — Repository creation / specification bootstrap

**State:** `FW_DONE`

The public `velantrian/Mentaury-Kernel` repository exists and the specification bootstrap is merged.

This historical completion does **not** imply implementation or runtime authority.

### MK-HIST-002 — v0.2.4 documentation reconciliation / provenance hardening

**State:** `FW_DONE`

The current documentation package preserves the v0.2.3 semantic architecture baseline while recording v0.2.4 document/routing reconciliation and reverified semantic pins.

### MK-HIST-003 — Threat ↔ scenario ID alignment

**State:** `FW_DONE` for current documentation scope

`SC-01…SC-16` are aligned between `docs/THREAT_MODEL.md` and `docs/CONFORMANCE_SCENARIOS.md` as documentation-level traceability. This does not mean executable conformance exists.

---

## 15. Update rules

Update this ledger only after resolving live evidence.

For every changed item:

- update `Last verified`;
- cite the exact live artifact or decision that changed the classification;
- preserve historical completion rather than deleting it without explanation;
- do not convert priority into authorization;
- do not convert an Issue into implementation permission;
- do not convert a research result into a Kernel invariant without a concrete uncovered composition failure;
- do not convert a documented conformance scenario into an executable test contract without explicit authorization;
- do not silently settle the permanent Notion↔GitHub authority model.

### Completion criterion for this ledger

A new AI with no old chat context should be able to determine:

```text
WHAT EXISTS
WHAT IS FINISHED
WHAT IS OPEN
WHAT IS UNCERTAIN
WHAT IS DEFERRED
WHAT IS FORBIDDEN
WHAT MUST BE VERIFIED
WHERE THE EVIDENCE IS
HOW TO CONTINUE SAFELY
```

while receiving **no automatic permission to implement the next milestone**.
