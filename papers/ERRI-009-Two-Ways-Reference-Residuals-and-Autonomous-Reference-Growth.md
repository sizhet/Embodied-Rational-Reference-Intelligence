# ERRI-009 — Two-Ways Reference Residuals and Autonomous Reference Growth

> A difference between two references is not necessarily a defect in either. It is an invitation to investigate what each can learn, what each should preserve, and what neither yet understands.

**Research framework:** Embodied Rational Reference Intelligence (ERRI)  
**Research series:** Part III — Reference Intervention Intelligence  
**Version:** v0.1.0  
**Date:** December 24, 2026  
**Status:** Proposed structural framework and open research relay

## Abstract

Embodied subjects generate and use rational references under developmental constraints. Encounters with other subjects, observations, and artificial intelligence expose differences between these references. This paper proposes a reciprocal structural framework for converting such differences into qualified opportunities for autonomous reference growth. Two-Ways CCC provides a candidate mechanism for identifying shared structures and directional residuals; differential trees organize residuals at multiple granularities; conditional inheritance permits local, reversible changes. Minimal Threshold Evolution (MTE) motivates economically accessible growth steps, while Method Evolution and Transfer (MET) addresses the learning and transfer of the methods that generate, compare, qualify, and revise references. The framework distinguishes missing knowledge, conflicting claims, incompatible purposes, translation uncertainty, and jointly unresolved questions. It does not presume that agreement is truth or that either participant is inherently authoritative. Human–AI cooperation is treated as a potentially reciprocal process, with explicit distinctions between human learning, session-level AI adaptation, and durable system learning. Proposed experiments evaluate retained competence, qualification accuracy, cost, and preservation of legitimate differences. The framework is a research proposal rather than a validated algorithm.

**Keywords:** Two-Ways CCC; directional residual; differential tree; conditional inheritance; autonomous reference growth; MTE; MET; reference intervention; human–AI cooperation.

## 1. From receiving an answer to growing a reference

Consider a learner who believes that a larger sample always guarantees a more reliable conclusion. A tutor explains that biased sampling can remain misleading even when the sample is large. The learner may accept the correction, but a deeper developmental opportunity exists: to acquire a method for asking how a sample was obtained, which population it represents, and which uncertainties remain.

The learner may also know something the tutor does not: the practical circumstances in which the data were collected. A useful exchange therefore involves more than transmitting a correct sentence. It involves identifying what is shared, what differs, which differences matter, and what evidence would qualify a change.

[ERRI-003](ERRI-003-Self-Generation-of-Rational-Reference-Systems.md) introduced reference generation; [ERRI-007](ERRI-007-Reference-Intervention-Intelligence.md) distinguished action, reference, and reference-generation-method interventions; [ERRI-008](ERRI-008-Beneficial-and-Harmful-Reference-Interventions.md) introduced a multidimensional qualification profile. This paper connects them through an explicit candidate computational loop.

## 2. Reference assets and comparison contracts

Let a subject S maintain a versioned reference R(S,t) at time t. For an MVP, represent it as a collection of typed nodes and links. Nodes may express observations, claims, goals, constraints, procedures, expectations, or verification methods. Links record dependencies, conditions, provenance, and conflicts.

Each node should identify its functional responsibility: recognitive, evaluative, generative, action, verification, or evolutionary. A node may serve several responsibilities; these roles need not be mutually exclusive.

A comparison requires a contract K specifying the question, perspective, scope, units, relevant time, permitted evidence, and intended use. It also records authorization to exchange information. Comparing two statements without their applicability conditions can create a residual that is merely an artifact of translation.

The proposed representation is deliberately modest. Natural language, tables, graphs, numerical models, and executable methods can coexist. A common schema is useful for comparison but should not force all intelligence into one encoding.

## 3. Two-Ways CCC as reciprocal comparison

Let A and B be two subjects. Under contract K, a comparison operator produces:

```text
Compare_K(R_A, R_B) -> (C, D_A, D_B, U, Q)
```

Here C denotes provisionally matched common structure; D_A denotes structures in A not adequately represented in B; D_B denotes structures in B not adequately represented in A; U records uncertain or unresolved correspondences; Q records explicit conflicts and their supporting evidence. These are conceptual outputs, not a canonical SI implementation or a claim that semantic comparison reduces to exact set subtraction.

Two-Ways CCC requires investigating both directions. A-to-B comparison can reveal a candidate contribution from A, while B-to-A comparison can reveal a different contribution from B. Directional mappings may differ in coverage, cost, and loss. A correspondence in one direction does not automatically establish an inverse correspondence.

A common component can be shared and false. A directional residual can be valuable, irrelevant, erroneous, or inaccessible. Qualification must remain distinct from matching. Even apparently common components may require inspection when their provenance is weak or their consequences are substantial.

![Two-Ways Reference Residuals and Autonomous Growth](../figures/Fig-008-Two-Ways-Reference-Residuals-and-Autonomous-Growth.png)

*Figure 8. Proposed reciprocal comparison, qualification, conditional inheritance, and verification loop. Planned repository illustration.*

## 4. Residuals are heterogeneous intelligence objects

A useful residual representation preserves the nature of the difference rather than assigning every difference a single distance score.

| Residual class | Example | Candidate response |
|---|---|---|
| Missing structure | One subject lacks a relevant verification method | Explain, demonstrate, and test transfer |
| Empirical conflict | Two claims predict incompatible observations | Seek discriminating evidence |
| Applicability difference | A method works under different environmental conditions | Preserve conditional branches |
| Purpose or value difference | Subjects prioritize different outcomes | Clarify tradeoffs; negotiate where needed |
| Translation uncertainty | Similar words carry different meanings | Refine mappings and request examples |
| Jointly open question | Neither subject can explain an observation | Register an open residual and investigate |

The jointly open question may be exposed by a third reference, a counterexample, or an unexpected outcome. It cannot generally be inferred from the symmetric difference of two existing representations alone.

Residuals may also involve uncertainty in magnitude, direction, or relevance. An empirical discrepancy can sometimes be quantified; a difference in values may require a structured description rather than a numerical subtraction. The framework does not impose a universal metric.

## 5. Differential trees and per-node intelligence

A reference may contain thousands of related claims and methods. Rebuilding it after every disagreement is costly and can introduce unnecessary instability. A differential tree is proposed as a task-relative organization of residuals, from broad functional responsibilities to localized differences.

```text
Reference comparison: choosing a reliable measurement
  Recognitive reference
    Shared: measurement has uncertainty
    Residual: definition of the measured population
  Verification reference
    Shared: repeated measurements can be useful
    Residual: sampling-bias detection method
      Candidate: compare sampling frame with target population
      Open: whether the frame itself is complete
  Action reference
    Residual: cost and feasibility of collecting new observations
```

The tree is a localization view, not necessarily the complete storage model. Cross-links may be needed when a single assumption affects multiple branches. An implementation should retain dependency links and use a graph or shared node identifiers rather than duplicate evidence as if it were independent.

Per-node intelligence includes the methods that recognize a residual, estimate its significance, propose a local change, and verify consequences. A coarse comparison may be sufficient for low-stakes tasks. Consequential residuals justify deeper inspection, including upstream assumptions and downstream affected nodes. This is a proposed computational economy, not a guarantee that hierarchical comparison always saves work.

## 6. Perspective translation before inheritance

Different subjects can organize the same domain using different concepts, scales, languages, or objectives. A reference inherited without translation may be syntactically intact but practically unusable.

Following the Dual-System Mountain-Echo Intelligence (DSMEI) direction, the caller should bear explicit responsibility for constructing and checking its mapping into the other system's available interface. A recipient can supply clarification and reject invalid mappings. A lightweight Digital Handshaking Profile can expose capabilities, schema, units, and limitations without requiring unrestricted disclosure of internal intelligence.

Mappings should retain provenance, confidence, and applicability. A failed mapping is an open residual, not evidence that the other subject lacks intelligence. Where translation is uncertain, ask for a concrete example or test rather than silently equating concepts.

## 7. Conditional inheritance and qualification

A directional residual becomes an inheritance candidate only after relevance and admissibility have been assessed. The receiving subject may accept a component fully, inherit it under conditions, retain it as a competing hypothesis, request further evidence, or decline it.

A candidate patch should record its source, target node, prerequisites, expected benefit, potential harm, verification plan, and rollback conditions. The eight dimensions introduced in ERRI-008 — evidence quality, understanding, alternatives, verification, subject agency, reversibility, evolutionary freedom, and external effects — provide a qualification profile.

Not all dimensions are compensatory. A large convenience gain does not automatically justify a severe loss of agency or an unacceptable safety risk. Hard constraints should be checked before optional preference scoring. Where consequences are uncertain, preserve the candidate separately from the operative reference.

Qualification is use-dependent. A provisional rule may be adequate for a classroom demonstration yet insufficient for a consequential professional decision. Retaining this distinction prevents a locally successful inheritance from becoming an unrestricted global claim.

## 8. MTE and the economics of local reference growth

Minimal Threshold Evolution (MTE) motivates the search for accessible evolutionary steps. A subject may be unable to adopt an entire unfamiliar reference system but capable of understanding and verifying one useful component. Such a component can create prerequisites for later growth.

For a candidate patch p, consider a threshold profile comprising comprehension effort, execution resources, verification cost, coordination cost, and switching or rollback cost. These dimensions need not share units. Feasibility is assessed against the subject's current resources and the task's constraints.

The objective is not to select the cheapest change regardless of quality. First exclude candidates that fail mandatory qualification; then compare feasible candidates by expected benefit, uncertainty, cost, and developmental opportunity. Sometimes a larger coordinated change is necessary because isolated patches would violate dependencies.

MTE also exposes a vulnerability: misleading references may spread precisely because they are easier to understand or adopt than better-qualified alternatives. A constructive AI intervention can reduce the comprehension and verification thresholds of reliable alternatives without weakening their evidence requirements.

## 9. An autonomous growth loop

The following pseudocode is a proposed MVP control structure, not an executable implementation.

```text
while a relevant task or growth opportunity exists:
    establish comparison contract and authorized scope
    obtain current reference versions and relevant observations
    localize common structures, directional residuals, conflicts,
        and uncertain mappings
    prioritize consequential residuals under available resources
    generate candidate patches and verification methods
    qualify candidates against evidence, purpose, and constraints
    select an admissible patch with subject authorization
    apply locally in a versioned trial or sandbox where feasible
    verify outcomes and inspect affected dependencies
    retain, revise, branch, or roll back the patch
    register unresolved residuals and update method evidence
    stop when task requirements are met or resources are exhausted
```

The loop can operate at different granularities and timescales. It may be triggered by an external question, an observed failure, a changed environment, or a subject's own inquiry. Autonomy means appropriate control over reference adoption and revision, not the absence of external assistance.

Rollback can restore a digital reference version, but it cannot necessarily undo real-world consequences or erase learned beliefs. High-stakes trials require stronger safeguards than version control alone.

## 10. Reference growth and method growth

A reference patch changes what the subject uses. A method patch changes how the subject generates, compares, qualifies, or revises what it uses. The distinction is essential to recursive intelligence growth.

Suppose a learner inherits the fact that a biased sample can mislead. That is a reference-level change. If the learner also acquires a reusable procedure for inspecting sampling frames, detecting missing populations, and checking uncertainty, a method-level change has occurred.

Method Evolution and Transfer (MET) concerns the development and transfer of such procedures. Method generation, execution, and verification should remain distinguishable. A proposed method is not qualified merely because it produces an attractive explanation. It needs evidence of execution and performance under declared conditions, including failures and counterexamples.

A method registry can record task type, input requirements, outputs, applicability, cost, evidence, version lineage, and known limitations. Method learning can then use residuals between predicted and observed performance to propose local variants. MTE concerns the accessibility of evolutionary steps; MET concerns the evolution and transfer of methods. They are complementary, not interchangeable.

## 11. Worked example: reciprocal learning in a community garden

A garden team uses a fixed watering schedule. An AI assistant proposes a moisture-based schedule. The team knows that one plot has poor drainage, a fact absent from the assistant's initial description. The assistant offers a procedure for comparing soil moisture observations with plant condition.

The common reference is the goal of healthy plants with reasonable water use. The team-to-AI residual is local drainage knowledge. The AI-to-team residual is a candidate measurement and decision method. An open residual is whether the available sensor readings are representative of the root zone.

Rather than replacing the entire schedule, the team trials a small adjustment on one suitable plot, records observations, and retains the previous procedure as a fallback. It checks whether the method is useful before extending it. The team may ultimately retain different rules for different plots.

This hypothetical example illustrates reciprocal contribution without assuming that the AI's suggestion is correct. The AI can incorporate the local fact into its current task context; durable AI learning would require a separate authorized storage or training mechanism. The team's retained competence can be tested by asking it to diagnose a new plot without the assistant.

## 12. Human–AI and collective reference growth

AI can help externalize tacit assumptions, translate between representations, generate counterexamples, and propose low-cost tests. Humans can contribute local evidence, practical constraints, purposes, and corrections. Neither contribution is automatically qualified.

Three distinct outcomes should be recorded: improved assisted performance, retained human competence, and improvement of the AI system. The last must distinguish temporary context adaptation from authorized persistent knowledge or method updates and from model training. Ordinary conversation does not establish that model parameters have changed.

At collective scale, Brain Unit Society Intelligence (BUSI) provides a related bottom-up cooperation direction. A group may maintain shared qualified references, operational agreements, legitimate local branches, and open residuals. It need not force all members into a single belief system. Access control, consent, and provenance become especially important when references contain personal or organizational information.

## 13. Proposed evaluation and baselines

An MVP can use synthetic low-stakes reasoning tasks with known missing facts, conflicting evidence, contextual exceptions, and legitimate preference differences. Participants receive different partial references. Some tasks include a deliberately erroneous common assumption to test whether agreement is mistaken for correctness.

Compare direct answer assistance, one-directional correction, and reciprocal residual-oriented assistance. Include a full-reference comparison baseline for computational cost where feasible. Control information availability and record time and interaction budgets. Use randomized assignment, a pretest, and independent scoring defined before data collection.

| Measure | Operational interpretation |
|---|---|
| Residual localization | Precision and recall against annotated consequential differences |
| Qualification accuracy | Appropriate acceptance, rejection, deferral, or conditional inheritance |
| Retained competence | Delayed unaided performance on new tasks |
| Difference preservation | Legitimate contextual or normative branches retained |
| Cost | Time, interactions, computation, and verification effort |
| Adverse effects | False corrections, overconfidence, dependency, and unauthorized disclosure |

Annotator disagreement should be reported rather than hidden in a single ground-truth label. Normative differences require a rubric for recognition and preservation, not an imposed correct preference. Pilot results should inform sample size and analysis plans. No results are claimed here.

## 14. Claims and testable hypotheses

The architectural proposition is that reciprocal residuals can be organized as candidate resources for reference and method growth. The following empirical hypotheses are separable and may fail independently:

- H1: Reciprocal comparison identifies more consequential complementary information than one-directional correction under matched resource budgets.
- H2: Localized conditional inheritance reduces unnecessary changes and verification cost relative to full-reference replacement, without unacceptable loss of task performance.
- H3: Method-oriented intervention improves delayed unaided transfer relative to answer-oriented assistance with comparable exposure.
- H4: Explicit classification of legitimate differences reduces erroneous convergence without materially impairing evidence-based correction.

Potential falsifiers include poor mapping accuracy, excessive interaction overhead, fragmented reference structures, weak transfer, and failure to detect shared errors. Negative findings should be retained as method evidence.

## 15. Boundaries and research relay

This proposal requires comparison with belief revision, truth maintenance, ontology alignment, model-based diagnosis, active learning, educational scaffolding, and distributed cognition. Its intended contribution is the integration of reciprocal comparison, localized qualification, conditional inheritance, and method growth within a subject-centered developmental framework, not a claim of priority over these established fields.

Open questions include scalable semantic alignment, uncertainty propagation across dependencies, detection of shared falsehoods, qualification under conflicting objectives, and long-term measurement of evolutionary freedom. The proposed tree representation and threshold profile require empirical comparison with alternative architectures.

The planned [SPEC-002](../specs/SPEC-002-Two-Ways-Reference-Comparison-and-Residual-Localization.md) will refine comparison interfaces; [SPEC-003](../specs/SPEC-003-Reference-Intervention-and-Qualification-Protocol.md) will specify qualification; [SPEC-004](../specs/SPEC-004-AI-Assisted-Reference-Growth-Evaluation.md) will refine evaluation. The [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md) will coordinate validation. These relative links anticipate repository assets not yet generated.

## 16. Conclusion

The most valuable outcome of a reference comparison is not necessarily agreement. It may be a newly recognized condition, a better verification method, a preserved local difference, or a question that neither participant previously knew how to ask.

Two-Ways CCC, differential organization, conditional inheritance, MTE, and MET offer a candidate structural path from such encounters to autonomous reference growth. Their effectiveness remains an empirical question. Their guiding objective is to make intelligence inheritance accessible without making the inheritor dependent on unquestioned authority.

> Compare in both directions, inherit under qualified conditions, and grow the methods by which future inheritance can be judged.

## Research relay

Previous: [ERRI-008 — Beneficial and Harmful Reference Interventions](ERRI-008-Beneficial-and-Harmful-Reference-Interventions.md).

Next: [ERRI-010 — The Dual Historical Advantages of Artificial Intelligence](ERRI-010-The-Dual-Historical-Advantages-of-Artificial-Intelligence.md).

The next paper moves from the structural mechanisms of reference growth to the potential interaction between AI-enabled productive capacity and the democratization of reference intelligence growth.
