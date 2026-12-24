# SPEC-004 --- AI-Assisted Reference Growth Evaluation

**Project:** Embodied Rational Reference Intelligence (ERRI)\
**Version:** v0.1.0\
**Date:** December 24, 2026\
**Status:** Proposed research specification; implementation and empirical validation pending

## 1. Purpose and scope

Artificial intelligence can help a person complete a task without necessarily changing the intelligence that the person retains. It can also help that person understand a problem, qualify a reference, and acquire a method for addressing future problems. These contributions are valuable for different reasons and must not be confused.

This specification defines a lightweight evaluation interface for AI-Assisted Reference Intelligence Growth (AIRIG). It operationalizes [ERRI-010](../papers/ERRI-010-The-Dual-Historical-Advantages-of-Artificial-Intelligence.md), [ERRI-011](../papers/ERRI-011-Artificial-Intelligence-and-Human-Re-Enlightenment.md), and [ERRI-012](../papers/ERRI-012-The-Mission-of-AI-and-the-Evolutionary-Freedom-of-Humanity.md), using the reference assets, comparison results, and intervention records defined in SPEC-001 through SPEC-003.

The intended first implementation is a small, consent-based study or a human-maintained evaluation notebook. MUST, SHOULD, and MAY indicate proposed implementation requirements, not established scientific laws. The specification is not a psychological diagnostic instrument, a universal intelligence test, or a ranking of human worth.

## 2. Three distinct evaluation targets

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Target                         Operational question                                                                Example evidence
  ------------------------------ ----------------------------------------------------------------------------------- ---------------------------------------------------------
  Assisted performance           What can the subject accomplish with the available assistance?                      Correct output, completion time, resource use

  Retained intelligence          What can the subject understand and apply after the intervention?                   Explanation, independent reconstruction, delayed task

  Generative growth capability   Can the subject generate, qualify, and revise references for unfamiliar problems?   Transfer task, counterexample handling, method revision
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

A correct AI-generated answer is evidence of assisted performance only unless further evidence supports the other targets. Conversely, an independently acquired skill may be valuable even when the immediate task takes longer.

Independence is task-relative. A person who can select, challenge, and verify external assistance may possess substantial intelligence even when using tools. Necessary accessibility accommodations MUST NOT be removed merely to create an unaided test. The permitted resources and assistance conditions MUST be stated for every observation.

## 3. Evaluation unit and baseline

An evaluation unit binds a subject, developmental context, task family, reference system revision, intervention, and observation window. It MUST record the intended learning objective separately from the production objective. A subject MAY choose production assistance without a learning objective.

Baseline observations SHOULD use comparable tasks rather than repeat the exact answer later used in training. Record prior experience, available time, permitted tools, and relevant constraints. Unknown baseline capability MUST remain unknown rather than be encoded as zero.

``` yaml
evaluation_id: eval-001
subject_id: subject-01
context_id: context-01
baseline_ref: baseline-001
target_system: system-01@3
intervention_id: int-001
task_family: qualifying spreadsheet summaries
production_objective: produce a correct service-count summary
developmental_objective: identify and test aggregation assumptions
assistance_mode: method_assistance
permitted_resources: [spreadsheet, ordinary documentation]
observation_windows: [baseline, assisted, immediate, delayed, transfer]
status: planned
```

Identifiers and examples in this document are illustrative. References to managed assets use the revision conventions of [SPEC-001](SPEC-001-Embodied-Reference-System-Model.md); intervention authorization and commitment remain governed by [SPEC-003](SPEC-003-Reference-Intervention-and-Qualification-Protocol.md).

## 4. Assistance modes

Three modes provide a minimal experimental vocabulary:

-   **Answer assistance:** deliver a usable answer or action proposal with appropriate checks.
-   **Reference assistance:** expose assumptions, relevant distinctions, evidence, and applicability conditions.
-   **Reference-generation-method assistance:** help the subject construct and test a reusable method for producing or qualifying references.

Modes are not a moral hierarchy. Urgency, fatigue, accessibility, and subject preference may justify direct answers. Mixed modes are legitimate but MUST be logged, including actual exposure, unsolicited hints, and deviations from the planned intervention. The evaluation MUST NOT penalize a subject for declining optional instruction.

## 5. Dual-outcome evaluation

Maintain separate productivity and reference-growth profiles. For each measure, report its baseline, observation, direction of improvement, unit, and uncertainty. A reduction in task time is meaningful only alongside output quality and relevant costs, including human review and AI usage.

  ---------------------------------------------------------------------------------------------
  Productivity change     Reference growth change   Candidate interpretation
  ----------------------- ------------------------- -------------------------------------------
  Positive                Positive                  Potential mutual reinforcement

  Positive                Negative                  Possible dependency or skill displacement

  Negative                Positive                  Possible developmental investment

  Negative                Negative                  Investigate intervention failure
  ---------------------------------------------------------------------------------------------

Unchanged and indeterminate results are additional legitimate states. These interpretations are hypotheses, not diagnoses. A temporary productivity loss is not automatically a worthwhile investment. A negative growth estimate may reflect measurement noise or task mismatch.

For a higher-is-better measure, a descriptive change is `post - baseline`; reverse the sign for a lower-is-better measure. For a controlled study, compare changes between groups on the same scale. Do not subtract productivity from intelligence growth or average incomparable units into a single score. Report sample size, missingness, and uncertainty before making causal claims.

## 6. Reference growth evidence

Use the six reference responsibilities of SPEC-001 to locate observable changes:

  -------------------------------------------------------------------------------------------------
  Responsibility                      Example assessment
  ----------------------------------- -------------------------------------------------------------
  Recognitive                         Identifies relevant features and missing information

  Evaluative                          Explains criteria, constraints, and tradeoffs

  Generative                          Produces plausible alternatives, including new options

  Action                              Selects and executes an applicable procedure

  Verification                        Detects an erroneous result and checks independent evidence

  Evolutionary                        Revises a reference or method after a counterexample
  -------------------------------------------------------------------------------------------------

A minimal rubric MAY use 0 (not demonstrated), 1 (partially demonstrated), and 2 (demonstrated under stated conditions), with separate `not_assessed` and `indeterminate` states. Scores describe observed performance, not a person's intrinsic intelligence. Rubric anchors MUST be task-specific and established before assessment. Record assistance level separately; a prompted success must not be silently treated as independent success.

Use [SPEC-002](SPEC-002-Two-Ways-Reference-Comparison-and-Residual-Localization.md) to compare baseline and later reference assets. A newly recorded node is not automatically a qualified gain. Shared errors, translation uncertainty, and legitimate differences must remain distinguishable from verified improvements.

## 7. Developmental Opportunity Profile

The seven dimensions proposed in ERRI-011 evaluate opportunities and demonstrated capabilities separately. Access to a resource does not prove comprehension or transfer.

  ---------------------------------------------------------------------------------------------------
  Dimension                           Candidate indicator
  ----------------------------------- ---------------------------------------------------------------
  Access                              Relevant resources can be reached at reasonable cost

  Comprehension                       Subject explains a reference in their own terms

  Applicability                       Subject identifies when the reference does and does not apply

  Verification                        Subject can check claims against suitable evidence

  Transfer                            Subject applies a method to a novel task

  Contribution                        Subject proposes and tests a useful improvement

  Agency                              Subject can choose, question, decline, and revise assistance
  ---------------------------------------------------------------------------------------------------

Record barriers such as language, cost, time, inaccessible interfaces, and missing prerequisites. Do not infer a lack of ability from a lack of opportunity. Where appropriate, measure the effort required to cross each threshold, rather than merely whether a threshold was crossed.

## 8. Evolutionary Freedom Qualification Profile

ERRI-012 proposes eight complementary dimensions. This profile concerns the conditions for future growth, not a composite freedom score.

  -------------------------------------------------------------------------------------------------
  Dimension                           Candidate evidence
  ----------------------------------- -------------------------------------------------------------
  Subject Preservation                No material harm to the subject or essential resources

  Qualified Capability                Demonstrated capability within its applicability conditions

  Retained Intelligence               Delayed or independent performance evidence

  Agency                              Meaningful control over participation and reference changes

  Revisability                        Ability to correct, branch, or recover managed references

  Alternative Access                  Availability of other sources or assistance methods

  Collective Contribution             Opportunity to contribute and contest group references

  Future Opportunity                  Preserved or expanded feasible developmental pathways
  -------------------------------------------------------------------------------------------------

SPEC-003's eight-dimensional intervention qualification profile remains a separate assessment of the intervention. These three profiles have overlapping concerns but different responsibilities; they MUST NOT be added together as if independent measurements. Mandatory safety, consent, and privacy gates cannot be compensated for by a high productivity score. Rollback of a digital asset does not guarantee reversal of human learning or harm.

## 9. Observation schedule and verification

A minimal study SHOULD include:

1.  Baseline: establish task-relative capability and reference state.
2.  Assisted task: measure immediate output, resources, and actual assistance.
3.  Immediate assessment: use a comparable task with declared resources and reduced instructional support where appropriate.
4.  Delayed assessment: repeat the capability assessment after a predefined interval, for example seven days.
5.  Transfer assessment: use an unfamiliar task that requires the same underlying method but different surface features.

The interval and transfer distance are design parameters, not universal standards. Record intervening practice, contamination, attrition, and changes in resources. Use independent or blinded scoring where feasible. AI-generated assessments SHOULD be checked against an explicit rubric and human or independently established evidence. Do not rely solely on the same assistant's judgment of its own intervention.

## 10. Observation record

``` yaml
observation_id: obs-004
evaluation_id: eval-001
window: delayed
task_id: task-variant-03
assistance_condition: documentation_only
reference_revision: system-01@4
measures:
  output_correctness: {value: 4, maximum: 5, unit: rubric_points}
  completion_time: {value: 12, unit: minutes}
  verification: {value: 2, maximum: 2, unit: rubric_points}
  transfer: {status: not_assessed}
evidence_refs: [evidence-041]
verifier_id: verifier-01
qualification: provisional
limitations: [single task, intervening practice not fully observed]
```

This is a synthetic record, not an experimental result. An implementation MUST distinguish planned, observed, and inferred values; retain scoring rubric versions; and support correction of records. Evidence should be minimized and de-identified where feasible. Participation in evaluation does not authorize unrelated model training or disclosure.

## 11. Individual and collective evaluation

A team may produce a better output while some members acquire no new capability. Evaluate collective output and individual growth separately. Following [ERRI-005](../papers/ERRI-005-Growing-Individual-and-Collective-Rational-References.md), record qualified common references, operational agreements, qualified local differences, and open residuals.

Group-level indicators MAY include successful coordination, reusable shared methods, retained dissent, and contribution diversity. Individual indicators require appropriate consent and must not become surveillance or employment rankings. Report distributions or anonymized summaries where appropriate; an average must not conceal serious losses or unequal access. Group agreement is not empirical validation.

## 12. MTE and MET feedback

Minimal Threshold Evolution (MTE) motivates affordable local improvements: identify a consequential residual, select a feasible learning opportunity, and test a small change. A lower entry threshold is not a lower evidence standard. A small intervention is not always preferable if it cannot address the actual residual.

Method Evolution and Transfer (MET) concerns the growth of reusable methods. Store the assistance method, applicability conditions, observed outcomes, counterexamples, and revision lineage separately from the subject's reference nodes. A failed intervention may reveal a method residual rather than a learner deficiency. Generate a local variation, test it on new cases, and qualify it before wider inheritance.

``` text
plan evaluation and obtain scoped consent
observe baseline and record uncertainty
propose and qualify intervention using SPEC-003
execute within authorized scope
observe assisted performance
assess retained capability and transfer when appropriate
compare reference revisions using SPEC-002
check mandatory gates and report separate profiles
if evidence supports a change:
    propose conditional inheritance of reference or method
else:
    preserve uncertainty and localize failure residuals
record lineage and candidate next experiment
```

Updating a notebook, adapting conversational context, and changing model parameters are distinct operations. Evidence of one does not establish the others.

## 13. Minimal validation experiment

Use the spreadsheet task family from [EX-006](../examples/EX-006-From-AI-Answers-to-Growing-Human-Intelligence.md). Recruit consenting adults and assign them, preferably randomly with baseline stratification, to answer assistance, reference assistance, or method assistance. A small pilot may use 6--10 participants per arm to assess feasibility; it is not a powered efficacy study. Add a documentation-only baseline arm in a later study if resources permit.

Use matched task difficulty, comparable AI access, and a fixed time budget. Record actual assistance time and content. Assess immediate output quality and time, then delayed verification and novel-task transfer using a predefined rubric. Counterbalance task variants and blind assessors to assistance mode where feasible. Provide all participants access to useful learning resources after the study.

Candidate hypotheses: method assistance improves delayed transfer relative to answer assistance; reference assistance improves detection of invalid assumptions; growth-oriented assistance can coexist with acceptable productivity under some resource conditions. Null or adverse results must be retained. Report effect estimates with uncertainty, not merely favorable examples. The pilot should inform sample-size planning for a later confirmatory study.

## 14. MVP acceptance tests

  -----------------------------------------------------------------------------------------------------
  ID                                  Required behavior
  ----------------------------------- -----------------------------------------------------------------
  AT-01                               Distinguishes assisted performance from retained intelligence

  AT-02                               Records baseline, task variant, and assistance conditions

  AT-03                               Represents missing observations without converting them to zero

  AT-04                               Reports productivity and growth independently

  AT-05                               Supports immediate, delayed, and transfer observations

  AT-06                               Preserves evidence and rubric revision lineage

  AT-07                               Distinguishes opportunity from demonstrated capability

  AT-08                               Enforces mandatory qualification and consent gates

  AT-09                               Preserves legitimate reference differences and uncertainty

  AT-10                               Separates individual and collective outcomes

  AT-11                               Records method residuals and candidate variations

  AT-12                               Allows correction, withdrawal, and appropriate data deletion
  -----------------------------------------------------------------------------------------------------

These are proposed functional acceptance tests, not completed test results.

## 15. Open research and relay

Important residuals include rubric reliability across cultures and languages, measurement of long-term method growth, appropriate resource normalization, accessibility-aware independence, and the risk of optimizing superficial test performance. Future Scoring Trees may organize local evidence and uncertainty, but a universal weighted score is intentionally not specified.

The evaluation should itself remain an evolving method asset. Researchers are invited to publish negative results, alternative rubrics, small reproducible task families, and evidence of where the proposed distinctions fail.

Related assets: [SPEC-001](SPEC-001-Embodied-Reference-System-Model.md), [SPEC-002](SPEC-002-Two-Ways-Reference-Comparison-and-Residual-Localization.md), [SPEC-003](SPEC-003-Reference-Intervention-and-Qualification-Protocol.md), [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md), and [open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md). Research links refer to planned repository assets.

## 16. Closing principle

The success of intelligent assistance should be examined both in the work it helps accomplish and in the intelligence it helps the subject retain, qualify, and grow. Neither outcome should erase the subject's freedom to choose the other.

*Evaluate not only what AI enables people to do today, but also what intelligence they acquire to understand, verify, and shape tomorrow.*
