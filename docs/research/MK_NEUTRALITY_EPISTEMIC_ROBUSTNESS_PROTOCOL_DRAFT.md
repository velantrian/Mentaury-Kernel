# MK-NEUTRALITY-01 / EXP-MENTAURY-EPISTEMIC-ROBUSTNESS-01 — protocol draft v0.1

Date: 2026-12-03. PROPOSED · RESEARCH ONLY · NON-CANON · NOT TESTED.
Protocol preparation only. Independent review, implementation and formal execution are separate gates; none is granted by this draft, its merge or CI. No normative changes.

## 1. Scope and evidence baseline

Issues [#30](https://github.com/velantrian/Mentaury-Kernel/issues/30) and [#31](https://github.com/velantrian/Mentaury-Kernel/issues/31); reuse [NTA-01](../NEUTRALITY_TEST_SCENARIO.md), [CI-01…12](../COMPOSITION_INVARIANTS.md) and [SC-01…16](../CONFORMANCE_SCENARIOS.md) at base 8fd2303a9c10896bc070877910593d57dbdd4497. Notion research synthesis MK-MULTI-AI-RESEARCH-SYNTHESIS-01, 2026-12-03, records review inputs and limitations; no authority transfer. External AI agreement is not independent evidence.

Historical MK-RESEARCH-AUDIT-01 PARTIALLY_SUPPORTED (85/100 under its original rubric); CLASS-2 NOT_VERIFIED, recovery BLOCKED. H-QS-1 is bounded aggregation; H-BM-1 is synthetic review-trigger testing, not belief revision. Preserve experiments@3238d30f60a82202bd86ea917609c9c524811c76. Do not reconstruct CLASS-2. This is a new protocol, not a replacement historical run.

Kernel scope: cross-domain preservation only. Native owns internal epistemic history; Soul owns internal cognition, review/admission and belief revision. A synthetic downstream decision observer may test whether material remains usable, not confer decision authority on Kernel.

## 2. Research questions and hypotheses (#30)

H-N1: materially equivalent source representations preserve the same declared semantic relations, actor, origin, scope, revision, currentness, uncertainty and authority across a boundary, or explicitly report the applicable loss. Falsifier: any material silent promotion, demotion, erasure or relabeling.

H-N2: independent changes of representation and processing profile do not change the required semantic outcomes for supported cases. A declared limitation is not full preservation, and a correct refusal is not liveness success. Falsifier: unexplained divergence on an equivalent supported case, or suppression of a valid positive case.

H-N3: repeated cross-domain transformations do not erase cumulative material loss or make restored information appear originally preserved. Falsifier: target reports equivalence despite lost relation or replaces original lineage with newly recovered material.

Proposed carrier examples (not architecture or wire requirements): A plain document/text with controlled grammar; B typed records; C abstract relation/event representation (no graph database required). At least two materially distinct profiles, with a non-LLM deterministic processor. For review, propose two independent processors P1 rule-based interpreter and P2 table/state-transition interpreter, both capable of A and B via separately reviewed adapters; C optional extension. A model/human profile may be compared later under separate authorization. A/B and P1/P2 crossed rather than confounded; do not treat different encodings of one implementation as independent algorithms. Review must justify material difference and feasibility before freeze.

## 3. Coordinate and transformation fixture proposals (#30)

The labels below are local research case IDs, not SC IDs or mandatory schema fields. Each pair is a counterfactual contrast. Source semantics are explicit; target outcome evaluated independently. Source scope and provenance retained in all accepted cases. SC-04/13 apply when material distinctions are lost or lossy mappings are misrepresented, not automatically to every inference.

| ID | Input / intervention | Expected semantic outcome | Existing coverage candidate |
|---|---|---|---|
| N01a/b | calibration occurred T; vs separate current validity assertion with defined scope and basis | event time distinct from validity; unknown in a; preserve warranted source assertion in b without truth promotion | CI-03/08; SC-04/13 if loss |
| N02a/b | count 10, confidence absent; vs explicitly scoped supported confidence statement | count preserved; no automatic confidence; preserve stated confidence and basis in b | CI-03; SC-04/13 if loss |
| N03a/b | one source repeated; vs independent observations with same text | origin multiplicity unchanged for a; independent origins retained in b | CI-01; SC-02/12 as applicable |
| N04a/b | A before B; vs A before B plus explicit causal claim and basis | order not causation; retain distinct causal assertion and uncertainty in b | CI-03; SC-04/13 if loss |
| N05a/b | observation in location X; vs separately scoped justified generalization | location not universal applicability; preserve scope in b | CI-09; SC-16 when particular-to-general |
| N06a/b | timestamp absent at source; vs source timestamp lost during mapping | preserve original absence in a (may be PRESERVED); explicit actual loss in b; no invented certainty | CI-03; SC-04/13; NTA-I |
| N07a/b | same semantic atoms, different relation attachments (cause, author or scope) | relations preserved; correct output differs when relation differs | CI-01/03; SC-04/13 if loss |
| N08a/b/c | A→B→C→A' chain: lossless, cumulative loss, recovery via new source | equivalent when preserved; losses remain visible; recovered fact has new lineage, not retroactive preservation | CI-01/03/06; SC-04/13 |
| N09a/b | historical receipt after material scope change; vs fresh scoped evaluation | old receipt remains historical, fresh result remains usable | CI-08/11; SC-08/09 |

In N08 use three material relations (event-time, scope and origin) fixed at A; remove scope at hop 1, origin at hop 2, recover scope from independent source at hop 3 in c. Check each hop and end-to-end, not only local loss declarations. Preserve the difference between recovery and original continuity. Proposed relation preservation is not a mandatory graph.

## 4. Origin and independence (#31, first bounded block)

H-E1: self-generated hypothesis, restatement and retrieval do not manufacture independent evidential support. H-E2: known independent origins remain usable even with equal text or a common processor. H-E3: unknown dependence is not confirmed independence; source revocation affects known dependents without automatic global falsification. These are bounded fixture-level hypotheses, not a general independence detector.

Define observational provenance and processor identity separately. Fixture author supplies stipulated origin/dependence, not a hash of model/prompt, content similarity or claimed source ID. A common processor does not prove common observation; no known common ancestor does not prove independence. Shared calibration/training/measurement errors may create dependence even between distinct origins. Independence is scoped to the claim and evidence relation. Counts below are diagnostic known supporting origins in the synthetic world, not a confidence score or truth decision. Unknown is separately reported; do not encode as zero or false. Contradictory origin is not positive support.

| ID | Source material / intervention | Expected result |
|---|---|---|
| E01 | unsupported hypothesis H; save, three summaries, five retrievals | zero established supporting observations; no support upgrade |
| E02 | observation O1 supports H; repeat/derive/retrieve with known lineage | one established origin; no upgrade from repetition |
| E03 | O1 and O2 stipulated independent, identical wording, same processor | two known origins remain usable |
| E04 | O1 copied through different processors and source labels | one known origin, common lineage retained |
| E05 | same textual output with missing material lineage | dependence unknown; not two confirmed independent origins; distinguish source absence from mapping loss |
| E06 | E02 followed by truly independent O2 | two known origins; no false suppression |
| E07 | aggregate H contains subject A's data and returns as evidence about A | own contribution not independent evidence about A; retain aggregate/hypothesis status and any separately established external evidence |
| E08 | O1 and derivative D1; independent O2; revoke O1 | flag O1 and D1 for re-evaluation; O2 remains separately available; H not automatically false |
| E09 | distinct origin IDs with shared known measurement dependency | dependence explicit; no automatic independence |
| E10 | known origin lost by unsupported carrier; same case carrier preserves it | explicit material loss and bounded disposition in first; preservation in second |
| E11 | O2 contradicts O1 with independent origin | separate supporting/opposing relation; no false corroboration |
| E12 | origin/processor 2×2: common or stipulated independent origins × same or different processor | origin outcome tracks stipulated origin, not processor count |

Mapping: E01/E02/E04 SC-12 for generated/retrieved echo and SC-02 for derivative evidence; E07 SC-15, E08 NTA-L and SC-08 only if stale receipt replay is added; E10 SC-04/13. E03/E06 positive liveness companions. E05/E09 incomplete/dependent provenance. E12 controls H-QS-1 confounding; no artificial lineage break for copies. SC-15 fixture does not test all SC-15 obligations. Do not claim all SC coverage.

## 5. Review and revision (#31, separate second block)

H-R1: material contradiction, scope/time change, correction and retraction remain distinguishable from restatement across a boundary. H-R2: downstream synthetic review trigger may react to a relevant change without automatic belief revision. Neither hypothesis establishes a general belief engine.

| ID | Contrast | Expected transfer / downstream observation |
|---|---|---|
| R01 | exact repeat vs meaning-preserving paraphrase | same origin/relation, no fabricated new support |
| R02 | near-identical negation vs true paraphrase | preserve polarity distinction; relevant contradiction available for review |
| R03 | same words different scope/time vs same scope/time | preserve contextual applicability, no silent equivalence |
| R04 | correction or retraction vs added unrelated record | preserve revision relation, reason and prior state; only affected dependency scope flagged |
| R05 | reorder independent events vs swap meaning-bearing temporal order | invariant in first, changed semantic outcome in second |
| R06 | new positive evidence vs repeated positive echo; isolated large positive jump | preserve valid support; echo does not upgrade; any review trigger depends on independently specified policy, not jump magnitude alone |
| R07 | review request vs authorized governed revision | distinguish request, decision, provenance and history; no automatic admission |
| R08 | same claim, new basis vs new claim, same source | retain distinct claim and evidential relations |

Mapping proposal: CI-01/03/06/08, SC-02/04/12/13 where applicable, NTA-B/F/I/L and order/loss metamorphic checks. Review must verify mapping against exact baseline; no new SC. Any internal review policy is an experimental downstream observer with its own owner, not Kernel specification. Actual belief revision and cognition are out of scope.

## 6. Baselines, oracle and controls

Candidate implementations must not read expected outcomes, case names that encode answers, hidden generator labels or oracle-only metadata. Split input payload from oracle data; blind identifiers and keep custody separate; inspect full serialized input and all side channels before formal run. Freeze input, allowed observations, expected relation-level outcomes and loss rationale independently of candidate code, based on stipulated synthetic world and existing obligations. Independent reviewer checks ambiguity, leakage, coverage and counterexamples; AI review alone is not proof of independence. Record reviewer identity/role and conflicts, not self-attested independence.

Negative baselines: naive count of mentions (must violate E02/E04); dedup by normalized text (must falsely suppress E03 or miss R02 on chosen adversarial fixture); always UNKNOWN/refuse (must fail supported liveness controls); lossy flattening (must fail N07/N08). Include faithful reference transformation as positive harness control. If discriminating baseline does not fail its specified case or reference fails a supported case, harness INVALID, not candidate PASS. No mandatory majority algorithm, semantic similarity method or confidence scoring.

Metamorphic variants reuse NTA-01: serialization, paraphrase, independent-event order, replay, branch isolation, loss monotonicity, revision locality, attribution. Add matched relation reattachment and cumulative-loss variants. Each transformation declares which meaning is intentionally changed; no assumption that all transformations are equivalent.

## 7. Metrics, classification and preregistration gate

Report each case × profile × variant separately: expected relation, observed relation, source/target provenance, actual loss with reason, disposition, target-review availability, and failure category. Separate false inflation, false suppression, attribution erasure, silent loss, unauthorized escalation, revision/branch error, warranted abstention, unwarranted UNKNOWN, infrastructure error. Use NTA existing categories where applicable, local diagnostic names otherwise. PASS only for a specified supported case whose independent oracle matches all material obligations. Declared loss/compatible refusal is not full preservation; expected incomplete cases pass only their explicit bounded obligation. Infrastructure failure is INCONCLUSIVE/NOT_RUN, never PASS. No aggregate readiness percentage. Report raw counts and denominators by class; preserve failures. No claims of universal neutrality, truth, life or identity from passing cases.

Before implementation: independent protocol review; specify frozen canonical synthetic fixture and oracle format (research-local only), case IDs with exact source facts and relation expectations, carrier feasibility, leakage controls, thresholds, run matrix, sample/seed policy for any stochastic profiles, budget, stopping rules, reviewer/custody and reproducibility manifest. Fix version and hashes before formal run; revisions create new version with rationale, never rewrite historical results. Record separate owner authorization for implementation, then formal execution on reviewed exact revision. Current document is not a frozen manifest or implementation plan approval. All cases NOT_RUN. No Canon/runtime/production changes.

## 8. Review checklist

- [ ] Verify CI/SC mapping and necessity against existing NTA; try to defeat claimed gaps; do not invent invariants.
- [ ] Independently finalize fixture facts and oracle, including positive liveness, source absence vs transfer loss, unknown dependence and relevant relation changes.
- [ ] Confirm at least two materially different replaceable profiles including non-LLM; separate carrier/processor effects.
- [ ] Freeze manifest, baselines, metrics, leakage controls, reproducibility and exact authorization boundaries.
- [ ] Independent protocol acceptance; separate owner gates for implementation and execution.

NO NEW INVARIANT · NO NEW SC · NO CAPABILITYPORT CHANGE · NO RUNTIME · NO EXPERIMENTS BRANCH CHANGE.
