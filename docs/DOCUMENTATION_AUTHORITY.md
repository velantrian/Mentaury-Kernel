# Mentaury-Kernel — Domain-scoped documentation authority

**Policy revision:** MK-DOC-AUTH-01 v0.1  
**Disposition:** ACTIVE — ratified and reconciled on 2026-11-29. See the activation record below. The [exact ratified policy revision](https://github.com/velantrian/Mentaury-Kernel/blob/db1eb3ad67755e4f93f3302e4a01e6eac9947ac7/docs/DOCUMENTATION_AUTHORITY.md) remains immutable; this status annotation does not alter its approved rules.  
**Source:** [Issue #2 — recorded owner direction, 2026-11-29](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252486231).  
**Scope:** Mentaury-Kernel documentation governance only. This is not a new composition invariant, semantic baseline, runtime contract or grant of authority over another project.

## Activation record — 2026-11-29

- Exact approved PR #26 HEAD: `4643689771d0e8fdad6e1fb23da89c129a65c00c`; merged revision: `db1eb3ad67755e4f93f3302e4a01e6eac9947ac7`; approved policy blob: `4266c5049be2ad9cd76a973a2620e9aae5423726`.
- [Owner's explicit ratification](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252819348); [exact-head CI](https://github.com/velantrian/Mentaury-Kernel/actions/runs/46240223430) and [post-merge CI](https://github.com/velantrian/Mentaury-Kernel/actions/runs/46240326796) succeeded. Bounded documentation diff review completed; independent review is not claimed.
- [Originating Notion page](https://app.notion.com/p/3b9ac84d054781b7a9a7e1a641bbcc55); [verified reconciliation and outstanding artifact mappings](https://github.com/velantrian/Mentaury-Kernel/issues/2#issuecomment-7252886881). Section 3 activation prerequisites are fulfilled; the former transitional arrangement is superseded. Individual artifact approval remains scoped to its own evidence. The live issue records closure.

## 1. Ownership by artifact class

| Artifact class | Owning surface | Admission and references |
| --- | --- | --- |
| Owner-approved conceptual architecture and semantic intent | Notion, under the Owner | Identify the exact approved section and version; draft ideas and later edits do not automatically amend Canon. |
| Versioned local engineering specifications and composition contracts | GitHub, under the Owner | `ARCHITECTURE.md`, `COMPOSITION_INVARIANTS.md`, `PROVENANCE_MATRIX.md`, `THREAT_MODEL.md`, `CONFORMANCE_SCENARIOS.md` and `spec/` are classified by their existing scope/status; only explicitly ratified revisions are normative to that extent. Preserve the existing semantic baseline v0.2.3 and document envelope v0.2.4. This policy does not ratify any of these artifacts wholesale. |
| Technical state and provenance | GitHub | Live commits, PRs, Issues, CI, settings, releases and source are evidence of repository state; `CURRENT_STATUS.md` is a dated orientation surface, not a substitute for live facts. |
| Research notes and evolving hypotheses | Notion is the primary research workspace; GitHub owns its exact published research artifacts | `research/`, `consciousness-architecture/` and experimental material retain their explicit non-Canon status; preserve provenance and cross-links. Neither surface automatically promotes research. |
| Historical provenance and founder lineage | Original dated source for each historical record | Keep the original record and links; mark supersession without rewriting history. `FOUNDER_ORIGIN_AND_LINEAGE.md` records lineage, not independent normative authority. |
| Implementation profiles and validation evidence | GitHub for the exact versioned artifacts and actual execution results | CapabilityPort profile v0 remains bounded structural conformance, profile status DRAFT; `conformance/`, `tests/` and CI do not authorize runtime, or broader executable SC scenarios. |
| Governance decisions and work tracking | Explicit Owner decision; GitHub tracks repository changes, Notion records conceptual decisions and reconciliation | `AUDIT_AND_FUTURE_WORK.md`, `AI_CONTEXT.md`, `AGENTS.md`, README files and Issue #2 are routing or status surfaces, not independent Canon. Repository mechanics remain under Issue #13 and its runbook. |

This inventory covers the existing artifact classes, not an assertion that every individual artifact has been ratified. A shared normative artifact must have a recorded owning surface, exact version/immutable revision or named frozen checkpoint, status, scope, decision reference and reciprocal reference where applicable. If an exact approval or mapping is missing, mark it unresolved; do not infer ratification. Existing upstream Native Kernel and Mentaury Soul pins, authority routing, statuses and reconciliation triggers remain untouched.

## 2. Conflict resolution

1. Identify the disputed statement and affected artifact class/scope; distinguish live facts, semantic intent, engineering specification, research and historical snapshots.
2. Record both exact versions and their provenance, approval/status and the observed divergence in the existing tracker. Preserve both originals. Do not select by recency, platform, CI or majority of AI reviewers.
3. Withhold the disputed interpretation or dependent normative change; unrelated work with undisputed authority may continue. If an applicable previously ratified rule exists, preserve its historical record and scope, but do not assume that it resolves the new conflict.
4. Obtain an explicit, bounded Owner decision identifying the selected wording/version and scope. If it affects upstream semantics, route to the owning domain; Mentaury-Kernel cannot override Native Kernel or Mentaury Soul.
5. Apply the authorized change through the appropriate review/change-control process, cross-reference the resulting revision on both surfaces, and verify readback. Record supersession and closure evidence without erasing history. No last-write-wins, automatic bidirectional sync or silent Canon promotion.

## 3. Activation and closure (Issue #2 section 1)

The previous transitional NOTION-FIRST arrangement remains until all activation evidence exists:

- explicit Owner ratification of this exact proposal revision, bound to the reviewed PR head (a general request to prepare a PR, a merge alone, or CI is not sufficient);
- bounded review of the exact diff, successful existing CI and merge of this policy;
- reconciliation in the originating Notion architecture: record the same artifact-class model, conflict rule, approval reference and pinned GitHub merge SHA; preserve the prior status snapshots and research; verify readback and resolve or explicitly record outstanding shared-artifact mappings.

Record these evidence links in Issue #2 and the ledger/status surfaces. Set MK-FW-001 to FW_DONE and close section 1 only after verified activation; keep unresolved artifact-specific conflicts separately identifiable and withheld. Section 2 Apache-2.0 is already implemented by [PR #25](https://github.com/velantrian/Mentaury-Kernel/pull/25). Section 3's existing bounded CapabilityPort profile remains unchanged; broader executable conformance stays deferred and requires separate explicit authorization. Issue #2 may be closed only after the remaining disposition is accurately recorded; closure never authorizes future conformance or runtime.

## 4. Non-authorizations

The Owner retains final semantic/architectural authority. AI may propose, compare, document and reconcile within granted scope; it cannot ratify Canon independently. Neither Notion nor GitHub is universally superior. Repository merge, a passed test, retrieval, navigation or a draft does not establish truth, identity, semantic approval, cognition, action, runtime or production authority.

No changes to semantic baseline v0.2.3, the 12 composition invariants, SC-01…SC-16, upstream semantic pins, technology neutrality, runtime status or Issue #13 settings are authorized by this policy.
