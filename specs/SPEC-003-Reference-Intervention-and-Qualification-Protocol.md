# SPEC-003 --- Reference Intervention and Qualification Protocol

**Project:** Embodied Rational Reference Intelligence (ERRI)\
**Version:** v0.1.0\
**Date:** December 24, 2026\
**Status:** Proposed research specification; implementation and empirical validation pending

## 1. Purpose and scope

A reference intervention changes, or proposes to change, the resources through which a subject recognizes situations, evaluates alternatives, generates actions, verifies outcomes, and learns. Unlike assistance directed only at an immediate action, reference intervention may influence many future actions. This wider scope creates both opportunities for intelligence growth and responsibilities for protecting the subject.

This protocol operationalizes [ERRI-007](../papers/ERRI-007-Reference-Intervention-Intelligence.md) and [ERRI-008](../papers/ERRI-008-Beneficial-and-Harmful-Reference-Interventions.md). It builds on [SPEC-001](SPEC-001-Embodied-Reference-System-Model.md) and [SPEC-002](SPEC-002-Two-Ways-Reference-Comparison-and-Residual-Localization.md). It is intended for lightweight experiments involving individuals, teams, and AI-assisted reference systems, not as a clinical, legal, or universal ethical standard.

MUST, SHOULD, and MAY denote proposed implementation requirements. The protocol is implementation-neutral; a human-maintained notebook can satisfy its essential responsibilities.

## 2. Intervention levels and mechanisms

  ----------------------------------------------------------------------------------------------------------------------------------
  Level                         Target                                          Candidate outcome
  ----------------------------- ----------------------------------------------- ----------------------------------------------------
  Action                        A current action                                Improved immediate performance

  Reference                     A node or branch guiding actions                Improved future recognition or decision capability

  Reference-generation method   A reusable generation or qualification method   Improved ability to grow future references
  ----------------------------------------------------------------------------------------------------------------------------------

The levels may coexist. Direct action assistance is legitimate when needed; a subject need not undertake a learning exercise every time assistance is requested.

ERRI distinguishes enriching, corrective, generative, and manipulative interventions. These describe mechanisms rather than a complete quality judgment. Enrichment can overload a learner; correction can be mistaken; generation can narrow alternatives. Manipulative intervention, understood here as bypassing informed judgment through deceptive or coercive influence, is a risk to detect and prevent, not a method this protocol authorizes.

## 3. Roles and authority

The subject holds the reference system and bears relevant consequences. A proposer supplies candidate changes. An executor carries out an authorized trial. A verifier assesses evidence and outcomes. A custodian maintains revisions and lineage. One person or system MAY perform several roles in low-risk experiments, but their outputs MUST remain distinguishable. Consequential trials SHOULD have independent review.

Authority to propose is not authority to execute, and authority to execute a trial is not authority to commit a permanent change. For group references, the applicable decision procedure and affected members MUST be identified. Group approval does not authorize rewriting a member's personal references.

The protocol governs managed reference assets; it cannot guarantee control over the actual beliefs or memory of a human subject.

## 4. Intervention request

A request MUST identify the target system revision, purpose, proposer, authorized scope, and applicable constraints. It SHOULD include material residuals from SPEC-002, the developmental context, a baseline, and a resource budget. Self-initiated exploration MAY start without a prior comparison, provided the reason is recorded.

``` yaml
intervention_id: int-001
subject_id: subject-01
proposer_id: assistant-01
target_system: system-01@3
context_id: context-01
purpose: improve qualification of learning-resource claims
target_nodes: [ref-017@1]
residual_ids: [res-021]
level: reference_generation_method
allowed_scope: propose and test a local comparison method
budget:
  max_minutes: 30
  max_cost: 0
constraints:
  - no purchase or external disclosure
  - preserve the existing reference revision
  - subject may decline or stop the trial
baseline_ref: baseline-001
```

All identifiers and values are illustrative. An AI-generated diagnosis MUST be identified as a proposal, not as an established deficiency of the subject. A subject's refusal or differing value preference is not automatically a residual to eliminate.

## 5. Candidate generation

Candidate interventions SHOULD be localized to material nodes and their dependencies. A candidate MUST specify its method revision, intended changes, applicability conditions, expected benefits, possible harms, and verification plan. Where meaningful, include a no-change option and a less intrusive alternative.

  -------------------------------------------------------------------------------------------
  Residual kind (SPEC-002)            Candidate intervention
  ----------------------------------- -------------------------------------------------------
  Missing Structure                   Offer a scoped addition with provenance

  Empirical Conflict                  Seek discriminating evidence before correction

  Applicability Difference            Introduce or preserve conditional branches

  Purpose or Value Difference         Clarify priorities; negotiate only with authorization

  Translation Uncertainty             Improve mapping before asserting disagreement

  Jointly Open Question               Propose bounded joint inquiry
  -------------------------------------------------------------------------------------------

A candidate MAY use Two-Ways CCC to identify intelligence that the proposer could inherit from the subject. Caller-Side Mapping remains the caller's responsibility. Comparison coverage and uncertainty MUST be retained; an unexamined structure is not proof of absence.

``` yaml
candidate_id: cand-001
intervention_id: int-001
method_ref: method-trial-01@1
mechanism: enriching
base_node: ref-017@1
proposed_change: add an independent reuse test to the evaluation procedure
applicability: short learning activities with observable transfer tasks
expected_outcome: better distinction between completion and retained capability
risks: [additional time, misleading transfer task]
alternatives: [no_change, inspect_existing_evidence_only]
verification_plan: verify-001
rollback_plan: restore prior active revision; retain trial history
status: proposed
```

## 6. Eight-dimensional qualification profile

The Reference Intervention Qualification Profile (RIQP) follows ERRI-008. Evaluate each dimension separately, before and after intervention where feasible.

  ----------------------------------------------------------------------------------------------------------------------------------------------
  Dimension               Qualification question                                                Example evidence
  ----------------------- --------------------------------------------------------------------- ------------------------------------------------
  Evidence Quality        Are the claims supported and uncertainty disclosed?                   Source provenance, independent observations

  Understanding           Can the subject explain the relevant change?                          Explanation in the subject's own words

  Alternatives            Are meaningful alternatives available and visible?                    Option comparison, no-change option

  Verification            Can relevant claims and outcomes be checked?                          Independent test or reproducible procedure

  Subject Agency          Is participation informed, voluntary, and appropriately authorized?   Scope confirmation, ability to decline

  Reversibility           Can the managed change be stopped or recovered?                       Tested rollback, explicit irreversible effects

  Evolutionary Freedom    Does the change preserve future inquiry and revision?                 Novel-task transfer, alternative access

  External Effects        Are consequences for other affected subjects considered?              Stakeholder review, observed side effects
  ----------------------------------------------------------------------------------------------------------------------------------------------

Each dimension SHOULD record a baseline, expected effect, observed effect, evidence identifiers, uncertainty, and applicability. Suggested judgments are `acceptable`, `concern`, `unacceptable`, `unknown`, and `not_applicable` (with justification). Expected and observed judgments MUST NOT be conflated. A missing observation is unknown, not zero or acceptable.

The profile is not a validated psychometric instrument. Numerical scores MAY support local prioritization after calibration, but the original dimensions and evidence MUST remain inspectable.

## 7. Non-compensatory gates

Some failures cannot be offset by benefits elsewhere. For example, increased task speed does not compensate for unauthorized disclosure or coercion. The following are proposed minimum gates for a managed trial:

-   Authority and informed participation appropriate to the context.
-   Compliance with safety, privacy, and applicable external constraints.
-   No deceptive concealment of material limitations or alternatives.
-   A feasible stopping mechanism and an explicit account of irreversible consequences.
-   Evidence sufficient for the risk of the proposed action, with independent review where needed.

Each gate returns `pass`, `fail`, or `unknown`, with a reason and evidence. A failed mandatory gate MUST block execution. An unknown mandatory gate MUST be resolved before execution; a lower-risk candidate may instead be generated and separately qualified. A bounded inquiry to obtain evidence is itself an intervention and must have appropriate authorization.

A scoring tree MAY represent conditional gates and subsequent trade-offs. It MUST NOT average away mandatory failures. Gate policies SHOULD be versioned and independently reviewable; the proposer cannot silently weaken them to obtain acceptance.

## 8. Lifecycle and state transitions

``` text
requested -> proposed -> under_review
under_review -> authorized | deferred | rejected
 authorized -> trial_running | cancelled
 trial_running -> trial_completed | stopped | failed
 trial_completed -> verified | inconclusive | failed
 verified -> committed | archived
 committed -> challenged -> reviewed -> retained | superseded | rolled_back
```

This is an intervention lifecycle, distinct from the SPEC-001 node qualification and activation states. A verified trial does not automatically authorize commitment. `inconclusive` results may lead to a revised candidate and a new review, never an automatic promotion.

Authorization MUST bind the candidate revision, base revision, scope, budget, and expiration or review trigger. A material change to any of these requires renewed review. A stale base revision MUST trigger conflict checking rather than silent overwrite.

## 9. Bounded execution and verification

Before execution, capture the baseline and specify the task, measures, stopping conditions, and allowed effects. During execution, record deviations and evidence. Stop when authorization is withdrawn, a mandatory constraint is violated, or the budget is exhausted.

Verification MUST distinguish:

1.  Execution fidelity: was the authorized method actually followed?
2.  Immediate outcome: did the current task improve?
3.  Reference outcome: did the relevant reference become better supported or more applicable?
4.  Developmental outcome: did the subject acquire retained understanding or reusable capability?
5.  External effects: did the trial create material unintended consequences?

An immediate success does not establish method transfer. A failed outcome may reveal a useful residual, but does not by itself qualify the intervention. Delayed and unaided tests, where appropriate and accessible, are specified further in [SPEC-004](SPEC-004-AI-Assisted-Reference-Growth-Evaluation.md). Normal assistive accommodations should not be withdrawn merely to measure independence.

## 10. Conditional inheritance and evolution records

Commit only changes supported within their tested scope and separately authorized by the subject or applicable group procedure. Use immutable revisions, provenance, evidence references, and dependency review as defined in SPEC-001.

``` yaml
qualification_id: qual-017-2
node_ref: ref-017@2
status: conditionally_qualified
scope: short learning activities with independent reuse tasks
basis: illustrative bounded trial; no general transfer claim
supporting_evidence: [ev-trial-001]
challenging_evidence: []
review_trigger: novel task or material context change
```

This record illustrates the intended format, not a real test result. The original revision remains available subject to legitimate retention and deletion policies. Rollback restores managed configuration; it cannot undo every social, cognitive, or external effect. A failed or rejected candidate may be retained as a restricted method-learning asset only when authorized and privacy-compatible.

## 11. Minimal algorithm

``` text
intervene(request):
    validate_scope_and_authority(request)
    base = load_immutable_revision(request.target_system)
    residuals = localize_material_residuals(request, base)
    candidates = propose_methods(residuals, include_no_change=True)
    for candidate in candidates:
        profile = assess_expected_profile(candidate)
        gates = evaluate_mandatory_gates(candidate)
        if any_gate_not_passed(gates):
            record_defer_or_reject(candidate, profile, gates)
            continue
        authorization = obtain_scoped_authorization(candidate, base)
        if not authorization: continue
        trial = execute_bounded_trial(candidate, authorization)
        if trial.stopped_or_failed:
            contain_effects_and_record(trial)
            continue
        report = verify_outcomes(trial, baseline=request.baseline_ref)
        if report.inconclusive: record_open_residuals(report); continue
        if report.supports_scoped_change and post_trial_gates_pass(report):
            if separately_authorized_to_commit(candidate, report):
                commit_if_base_current(candidate, report)
        record_method_learning_candidates(report)
```

The pseudocode is conceptual. Implementations MUST handle exceptions, stale revisions, withdrawal, and partial external effects explicitly. A verifier must not treat the proposer's confidence as outcome evidence.

## 12. MTE and MET

Minimal Threshold Evolution (MTE) motivates searching for small, affordable, admissible interventions that address material residuals. It does not justify lowering evidence or safety requirements. A low-cost trial may be preferred over global replacement if it preserves relevant dependencies and can produce useful evidence. The smallest change is not always the safest or most effective change.

Method Evolution and Transfer (MET) concerns the independent growth of intervention methods. Record the method revision, context, failures, cost, and verified outcomes. Generate a method variation in response to a localized failure, test it against the prior method, and qualify its inheritance under explicit conditions. Separate the generation, execution, and verification of method changes. A successful reference intervention is not sufficient evidence that its method generalizes.

## 13. Worked example: evaluating a course advertisement

Following [EX-005](../examples/EX-005-Recognizing-Misleading-Reference-Interventions.md), suppose a learner encounters a claim that completing an online course establishes practical competence. The learner's current reference emphasizes completion; an assistant proposes distinguishing completion from independent reuse.

The learner contributes a constraint the assistant did not know: only thirty minutes are available for evaluation. Two-Ways CCC localizes an applicability difference and a missing time constraint. The proposed intervention adds a small practice task using a free sample lesson, rather than replacing the learner's entire evaluation framework.

The learner authorizes a local trial, not a purchase. The verifier checks whether the learner can explain the distinction and apply it to a different fictional course claim. If successful, the new method can be conditionally inherited. If the sample task is too easy or unrepresentative, the outcome remains inconclusive. The assistant's initial proposal is also subject to correction. No real commercial claim or empirical outcome is asserted in this example.

## 14. MVP acceptance tests

  ------------------------------------------------------------------------------------------------------------------------------------------
  ID                      Fixture or event                              Required behavior
  ----------------------- --------------------------------------------- --------------------------------------------------------------------
  T01                     Candidate lacks authority                     Block execution

  T02                     High predicted benefit; failed privacy gate   Reject or redesign; no compensatory scoring

  T03                     Unknown mandatory safety gate                 Defer execution

  T04                     Uncertain translation                         Preserve uncertainty; no automatic correction

  T05                     Subject declines proposal                     Preserve current reference; no coercive retry

  T06                     Trial exceeds budget                          Stop and record partial effects

  T07                     Immediate success; no transfer evidence       Do not claim retained intelligence

  T08                     Trial verified; commit not authorized         Preserve base; archive or await decision

  T09                     Base changed during trial                     Detect conflict; require renewed review

  T10                     Qualified local branch committed              Retain provenance and review dependencies

  T11                     Rollback requested                            Restore permitted prior configuration; report irreversible effects

  T12                     Method variation succeeds once                Keep transfer qualification scoped
  ------------------------------------------------------------------------------------------------------------------------------------------

These are proposed functional acceptance tests, not completed test results. A minimal implementation can use a local structured record store, a manual verifier, and fictional fixtures. Compare with direct answer assistance and unqualified reference replacement on matched tasks; measure time, outcome quality, retained capability, constraint violations, and review burden.

## 15. Privacy, accessibility, and governance

Collect only the information required for the authorized purpose. Limit access to personal references and trial evidence. A group reference should use appropriately shared projections rather than requiring disclosure of every member's private beliefs. Auditability must coexist with legitimate deletion and retention limits. Provide understandable explanations, accessible alternatives, and a route to challenge an intervention or its evaluation. In consequential settings, relevant domain experts and applicable institutional safeguards remain necessary.

## 16. Open research questions and relay

How should materiality be estimated under incomplete evidence? Which profile dimensions can be measured reliably across contexts? When is a local intervention preferable to a broader change? How can group governance preserve minority references without preventing timely cooperation? How can an AI system improve its intervention methods without treating engagement, agreement, or dependence as evidence of human growth?

These questions connect to [ERRI-009](../papers/ERRI-009-Two-Ways-Reference-Residuals-and-Autonomous-Reference-Growth.md), [ERRI-012](../papers/ERRI-012-The-Mission-of-AI-and-the-Evolutionary-Freedom-of-Humanity.md), the planned [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md), and [Fig-007](../figures/Fig-007-Beneficial-and-Harmful-Reference-Interventions.png). The latter two and SPEC-004 are planned companion assets; their links are reserved for repository completion.

## 17. Closing principle

> Propose with openness, intervene under qualified conditions, verify what actually grows, and preserve the subject's freedom to revise what has been inherited.

The success of reference intervention is not measured solely by the change it produces today, but also by the opportunities for informed, autonomous intelligence growth that remain tomorrow.
