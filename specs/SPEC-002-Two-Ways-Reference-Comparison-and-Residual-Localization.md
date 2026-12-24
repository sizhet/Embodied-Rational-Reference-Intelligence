# SPEC-002 — Two-Ways Reference Comparison and Residual Localization

**Project:** Embodied Rational Reference Intelligence (ERRI)  
**Version:** v0.1.0  
**Date:** December 24, 2026  
**Status:** Proposed research specification; implementation and empirical validation pending

## 1. Purpose

A subject can grow its rational references by comparing them with those of another subject, with observed outcomes, or with an alternative version of its own intelligence. Comparison is valuable not merely because it reveals agreement, but because it exposes locally actionable differences and opportunities for joint discovery.

This specification operationalizes [ERRI-009](../papers/ERRI-009-Two-Ways-Reference-Residuals-and-Autonomous-Reference-Growth.md) using the entities defined in [SPEC-001](SPEC-001-Embodied-Reference-System-Model.md). It specifies a lightweight Two-Ways CCC interface, residual localization, differential organization, and conditional inheritance. It does not prescribe a unique similarity metric, database, or learning architecture.

The words MUST, SHOULD, and MAY denote proposed implementation requirements. They do not imply that the proposed mechanism has been validated as a general model of human cognition.

## 2. Design principles

- Compare both ways: neither participant is presumed to possess the complete or correct reference.
- Separate structural correspondence, semantic agreement, evidence qualification, and operational agreement.
- Localize before intervening: prioritize material residuals rather than replacing an entire reference system.
- Preserve legitimate differences, unknowns, and original source representations.
- Separate method generation, execution, and verification.
- Make inheritance conditional, auditable, and reversible at the reference-configuration level.
- Permit incomplete comparison under explicit resource and access constraints.

## 3. Comparison request and scope

A comparison operates on immutable revisions of two reference systems, A and B, for a declared purpose and context. Each system follows the logical representation in SPEC-001: nodes, links, evidence, residuals, methods, qualifications, and history.

A request MUST identify the two revisions, purpose, caller, permitted disclosure scope, and comparison method revision. It SHOULD identify materiality criteria, resource limits, and required verification. Only authorized projections of either system may be compared.

```yaml
comparison_id: cmp-001
caller_id: subject-A
left_system: system-A@3
right_system: system-B@2
purpose: plan a community learning event
comparison_context: weekend pilot session
allowed_roles: [recognitive, evaluative, generative, action, verification, evolutionary]
method_ref: method-compare-01@1
mapping_ref: mapping-AB@1
budget:
  max_candidate_pairs: 40
  max_depth: 3
materiality_criteria:
  - affects participant access
  - affects safe delivery
  - affects the ability to evaluate learning
```

All identifiers and values in this specification are illustrative. A budget limits exploration, not the truth of the result. Unexamined nodes MUST remain distinguishable from nodes examined and found unmatched.

## 4. Perspective translation and caller-side mapping

Different reference systems may use different vocabularies, units, granularity, purposes, or evidence standards. A literal match is not necessarily semantic equivalence; different wording is not necessarily disagreement.

Following DSMEI, the caller is responsible for constructing and qualifying the mapping needed for its request. The responding system can disclose its supported vocabulary, schema, scope, and capabilities through a Digital Handshaking Profile. It is not required to adopt the caller's perspective.

Mappings SHOULD record source and target roles, transformation, applicability, loss, uncertainty, and provenance. The reverse direction MUST be evaluated separately where a mapping is asymmetric or lossy. A round-trip test can reveal translation loss but cannot by itself establish semantic validity.

```yaml
mapping_id: mapping-AB
revision: 1
source_perspective: library_operations
target_perspective: learning_facilitation
correspondence:
  source_term: attendance
  target_term: participants_present
  relation: conditional_equivalence
  condition: unique people counted during the same session
  limitations: does not measure learning
status: candidate
```

An uncertain mapping produces a Translation Uncertainty residual. It MUST NOT be silently promoted into an empirical conflict or a common qualified reference.

## 5. Two-Ways CCC interface

Let `A_p` and `B_p` be authorized projections under comparison purpose `p`. Let `T_AB` and `T_BA` be the directional mapping methods. The comparison returns:

```text
Compare(A_p, B_p, T_AB, T_BA, p)
  -> (C, D_A, D_B, U, O, K)
```

| Output | Meaning |
|---|---|
| C | Candidate common structures, with correspondence and qualification records |
| D_A | Residuals anchored in A relative to the mapped B projection |
| D_B | Residuals anchored in B relative to the mapped A projection |
| U | Mapping and comparison uncertainties |
| O | Jointly open questions discovered during comparison or exploration |
| K | Coverage, cost, provenance, and method metadata |

This is a proposed interface, not a claim that CCC is ordinary set subtraction. Correspondence can be one-to-one, one-to-many, many-to-one, or unresolved. Directional residuals can differ in meaning, scope, and practical importance. A conflict may have two directional records linked by a shared relation identifier; these MUST NOT be counted as two independent conflicts in aggregate metrics.

Common structure MUST retain both source references. Commonality alone does not establish correctness: both systems may inherit the same error or rely on the same evidence source.

## 6. Candidate localization and fine comparison

A minimal implementation MAY use two stages. First, inexpensive candidate localization narrows the search by roles, types, names, scope, dependency neighborhoods, or semantic retrieval. Second, fine comparison examines the candidate content, applicability, evidence, and translation quality.

Candidate filtering SHOULD favor recall for material references. Approximate retrieval, including embeddings or LLM proposals, MUST NOT serve as proof of equivalence. The implementation SHOULD retain rejected candidate pairs and a reason code when feasible. A full pairwise baseline on small fixtures can estimate missed matches.

For each candidate pair, evaluate separately:

| Dimension | Example result |
|---|---|
| Structural correspondence | same role; different granularity |
| Semantic relationship | equivalent, narrower, broader, incompatible, unknown |
| Applicability | overlapping, disjoint, conditional, unknown |
| Evidence relationship | shared source, independent support, conflict, missing |
| Operational compatibility | compatible for the current task, incompatible, unknown |

No universal numerical threshold is required. A scoring tree MAY prioritize review, but uncertainty and non-compensatory constraints MUST remain visible. A high semantic similarity score cannot compensate for incompatible units or missing safety evidence.

## 7. Residual taxonomy and handling

| Residual kind | Detection condition | Candidate response |
|---|---|---|
| Missing Structure | Relevant reference has no established counterpart within examined scope | Propose addition or conditional inheritance |
| Empirical Conflict | Comparable empirical claims disagree under aligned conditions | Seek discriminating evidence or test |
| Applicability Difference | References apply under different conditions | Preserve scoped branches |
| Purpose or Value Difference | Goals, priorities, or evaluation criteria differ | Clarify, negotiate, or preserve difference |
| Translation Uncertainty | Mapping is incomplete, ambiguous, or lossy | Improve translation and defer stronger claims |
| Jointly Open Question | Neither reference supplies a qualified answer to a discovered question | Joint exploration or third-source inquiry |

Multiple kinds MAY be assigned to a residual, with one primary kind for routing. Classification is revisable. A missing structure is not necessarily a deficiency; it may be irrelevant to the other subject's purpose. Jointly open questions need not have a source node on either side and cannot generally be derived from subtraction alone.

A residual record extends SPEC-001 with directional anchoring and comparison metadata:

```yaml
residual_id: res-021
left_ref: ref-A-17@1
right_ref: ref-B-03@2
comparison_context: weekend pilot session
kind: applicability_difference
status: open
statement: Attendance is useful for capacity planning but does not establish learning.
impact: material_to_current_decision
candidate_method: method-trial-01
comparison_id: cmp-001
direction: A_relative_to_B
relation_id: relation-008
mapping_ref: mapping-AB@1
qualification: candidate
coverage: examined
```

For a missing counterpart, the absent reference MAY be null with an explicit reason. Restricted information MUST be labeled inaccessible rather than absent. Qualification refers to the residual interpretation, not the truth of either source node.

## 8. Differential trees and Per-Node Intelligence

A differential tree is a purpose-specific view of comparison results. It organizes shared structure and local residuals at multiple granularities. It need not replace the underlying reference graph. Cross-links preserve dependencies that do not fit a tree.

```text
Weekend learning event
  Common: deliver a feasible, useful session
  Evaluative references
    Common: track participation
    A-side: capacity and staffing constraints
    B-side: independent learning transfer
    Open: suitable transfer measure for a short session
  Action references
    Common: conduct a bounded pilot
    A-side: accessible room arrangement
    B-side: differentiated learning exercises
```

Each node MAY attach a comparison method, qualification method, candidate intervention, and local review policy. This is Per-Node Intelligence: the ability to assign appropriate intelligence responsibilities to local structures rather than forcing one global algorithm onto every residual.

A parent-level match MUST NOT automatically qualify all descendants. A local residual MUST NOT automatically invalidate an entire parent. Material dependency changes SHOULD trigger targeted review. Tree aggregation SHOULD deduplicate shared residual relation identifiers and distinguish unresolved from unexamined branches.

## 9. Materiality and resource-aware scheduling

A residual's priority depends on the current purpose, expected consequences, uncertainty, dependencies, and cost of further investigation. Priority is distinct from truth and from qualification.

A minimal scheduler can use three tiers: blocking, material, and exploratory. Blocking safety or authorization issues require resolution or deferral before activation. Material residuals receive bounded investigation. Exploratory residuals remain available for future growth.

MTE (Minimal Threshold Evolution) motivates feasible local steps that reduce the cost of entering a useful next stage of intelligence growth. It does not justify selecting the cheapest change regardless of consequences. The scheduler SHOULD record cost, expected benefit, and unresolved risks, and SHOULD permit escalation to a broader comparison when local analysis fails.

## 10. Conditional inheritance and local growth

A comparison result is a proposal resource, not permission to modify either reference system. Each subject independently decides which candidate changes may be considered, subject to applicable authority and safety constraints.

The following sequence is recommended:

1. Select a material residual and identify its source revisions.
2. Propose a local addition, revision, branch, or retained difference.
3. Check translation, applicability, evidence, authorization, and dependencies.
4. Define a bounded trial and acceptance criteria before execution.
5. Collect outcome evidence and qualify the candidate independently of its generator.
6. Commit a new revision, retain the candidate, reject it, or defer review.
7. Record lineage, remaining residuals, and method-learning opportunities.

A committed change MUST use the evolution event model of SPEC-001. Concurrent changes to a base revision require rechecking dependencies before commit. Restoring an earlier reference configuration does not reverse real-world consequences. For consequential actions, independent safety review may be required.

## 11. Minimal algorithm

```text
function compare(request):
    A, B = load_authorized_immutable_projections(request)
    mappings = load_directional_mappings(request)
    pairs, coverage = localize_candidates(A, B, mappings, request.budget)
    results = []
    for pair in pairs:
        results.append(fine_compare(pair, mappings, request.purpose))
    C, DA, DB, U = classify_directional_results(results, coverage)
    O = propose_joint_questions(C, DA, DB, U)
    tree = build_differential_view(C, DA, DB, U, O)
    queue = prioritize(tree, request.materiality_criteria)
    return comparison_record(C, DA, DB, U, O, coverage, tree, queue)

function propose_growth(comparison, subject):
    for residual in authorized_material_residuals(comparison, subject):
        candidate = generate_local_change(residual)
        if eligible_for_bounded_trial(candidate):
            yield candidate_with_predeclared_acceptance_criteria(candidate)
        else:
            yield deferred_candidate(candidate)
```

Execution and verification occur outside the comparison function. The comparison MUST NOT automatically commit its own proposals. The joint-question generator may return no questions; it must not fabricate missing knowledge merely to populate a field.

## 12. Worked example: a team's growing reference

Consider the fictional library team in [EX-004](../examples/EX-004-A-Team-Growing-Its-Collective-Reference.md). A coordinator prioritizes attendance, accessibility, and staffing. A facilitator prioritizes understanding and independent reuse. Both want a useful event.

Their common purpose is an operational agreement, not evidence that either evaluation method is sufficient. Attendance and learning transfer are complementary measurements. The coordinator's room constraints can be inherited by the facilitator's plan; the facilitator's transfer task can be inherited as a candidate verification method by the coordinator.

The team discovers a jointly open question: how can learning be evaluated without making a short community event burdensome? It proposes a voluntary two-minute transfer exercise. The proposal is not yet qualified. A pilot records participation, completion, accessibility feedback, and the exercise's limitations. If the exercise is burdensome or misleading, it is revised or retired without abandoning the attendance reference.

The group asset distinguishes Qualified Common Reference, Operational Agreement, Qualified Local Difference, and Open Residual. Individual members retain their own references and may challenge the group interpretation. This is a small example of Bottom-Up reference co-growth in BUSI.

## 13. Comparison methods as growing intelligence assets

MET (Method Evolution and Transfer) concerns the learning and evolution of methods themselves. Comparison failures can expose residuals in candidate retrieval, perspective translation, classification, prioritization, or qualification methods.

For example, a lexical matcher may confuse attendance with learning. A candidate method revision introduces role-aware semantic comparison and explicit applicability checks. The revised method is evaluated against a frozen set of annotated examples and a held-out set of new contexts. Improvement on one case does not qualify the method for unrestricted reuse.

Method proposals, executions, and validation results SHOULD be stored separately. A method revision MUST preserve its predecessor, evaluation scope, and known limitations. An AI assistant's temporary adaptation within a conversation is not evidence of persistent method storage or model parameter learning.

## 14. MVP acceptance checks

| ID | Fixture | Expected result |
|---|---|---|
| T01 | Identical claims with shared provenance | Common candidate; no independent corroboration inferred |
| T02 | A has a relevant node absent from fully examined B | A-side missing structure; reverse view preserves anchor |
| T03 | Same wording, different units | No unqualified equivalence |
| T04 | Conflicting claims with aligned scope | Linked directional conflict records |
| T05 | Different legitimate goals | Purpose/value difference; no automatic overwrite |
| T06 | Ambiguous translation | Translation uncertainty; conflict deferred |
| T07 | Budget exhausted or access restricted | Unexamined or inaccessible, not confirmed missing |
| T08 | One-to-many correspondence | All source revisions retained |
| T09 | Local change affects a dependent branch | Targeted review triggered |
| T10 | Candidate rejected after trial | Original revision retained; evidence and lineage recorded |
| T11 | Joint question without source nodes | Open question recorded with discovery provenance |
| T12 | Comparison method revised | Separate method revision and held-out evaluation |

These are proposed functional acceptance tests, not completed test results.

## 15. Evaluation and research boundaries

An MVP SHOULD compare a full pairwise baseline, a one-way comparison baseline, and the proposed two-way localized approach under comparable budgets. Use small annotated fixtures first, then heterogeneous reference systems. Report correspondence precision and recall, residual classification agreement, material residual recall, coverage, review cost, false equivalence rate, and downstream trial outcomes. Human annotation disagreement should be retained rather than concealed by a single ground-truth label.

Potential hypotheses are that directional comparison improves material residual discovery, localization reduces review cost at comparable recall, and conditional inheritance reduces inappropriate transfer. These effects may fail when translation is poor, the candidate filter misses relevant structures, or review costs exceed the benefit of local growth. The specification does not establish that all reference systems admit reliable comparison, nor that every residual can be resolved.

## 16. Research relay and related assets

- [SPEC-001 — Embodied Reference System Model](SPEC-001-Embodied-Reference-System-Model.md)
- [SPEC-003 — Reference Intervention and Qualification Protocol](SPEC-003-Reference-Intervention-and-Qualification-Protocol.md)
- [SPEC-004 — AI-Assisted Reference Growth Evaluation](SPEC-004-AI-Assisted-Reference-Growth-Evaluation.md)
- [ERRI-009 — Two-Ways Reference Residuals and Autonomous Reference Growth](../papers/ERRI-009-Two-Ways-Reference-Residuals-and-Autonomous-Reference-Growth.md)
- [Fig-008 — Two-Ways Reference Residuals and Autonomous Growth](../figures/Fig-008-Two-Ways-Reference-Residuals-and-Autonomous-Growth.png)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Links to later assets are planned repository-relative paths. Open research directions include learned perspective mappings, incremental differential maintenance, uncertainty-aware scoring trees, and joint discovery beyond existing reference structures. These are relay opportunities rather than mandatory v0.1.0 features.

## 17. Closing principle

> Compare in both directions, localize before changing, inherit under qualified conditions, and preserve the differences from which future intelligence may grow.

The purpose of comparison is not to make every subject identical. It is to make shared intelligence, legitimate differences, and unresolved questions available for responsible, autonomous growth.
