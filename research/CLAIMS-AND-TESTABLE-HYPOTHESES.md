# ERRI — Claims and Testable Hypotheses

**Embodied Rational Reference Intelligence (ERRI)**  
Research companion · v0.1.0 · December 24, 2026  
Status: proposed research framework; empirical validation pending

## 1. Purpose and epistemic status

ERRI investigates how developmentally bounded embodied individuals and collectives generate, qualify, use, inherit and grow rational reference systems, and how artificial intelligence may support that growth. This document translates the research direction into propositions and experiments that can be challenged by subsequent researchers.

A reference is rational here in a qualified, contextual sense: it is open to examination in relation to purposes, evidence, constraints and consequences. Self-generation does not guarantee correctness. Agreement does not guarantee truth. Growth in structural size does not guarantee growth in intelligence.

The identifiers below are local to this document. They are proposed research identifiers, not records of completed experiments. Four epistemic categories are maintained:

| Category                     | Meaning                                                          | Appropriate examination                                        |
|------------------------------|------------------------------------------------------------------|----------------------------------------------------------------|
| P — Foundational proposition | Conceptual premise or bounded theoretical claim                  | Logical analysis, counterexamples, scope revision              |
| S — Structural hypothesis    | Proposed advantage of an engineering representation or mechanism | Implementation, ablation, benchmark                            |
| H — Empirical hypothesis     | Predicted observable difference under stated conditions          | Controlled comparison and replication                          |
| N — Normative commitment     | Desired direction of AI and human development                    | Ethical deliberation, trade-off analysis, feasibility evidence |

A normative commitment is not proven by an experimental performance improvement. An unsuccessful experiment need not invalidate every conceptual premise, but it must constrain the claim actually tested.

## 2. Foundational propositions

| ID   | Proposition                                                                                                | Boundary or challenge                                                                                           |
|------|------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| P-01 | Continued embodied existence requires some regulation of interaction with an environment.                  | Not every entity or process is an autonomous embodied subject.                                                  |
| P-02 | A subject’s available intelligence is developmentally and contextually bounded.                            | Bounds differ across tasks, tools, communities and time; they are not fixed personal ceilings.                  |
| P-03 | In consequential situations, action, delay and abstention can all have consequences.                       | Some decisions can safely be deferred or delegated; urgency must be established rather than assumed.            |
| P-04 | Subjects can construct and revise references through experience, inheritance, comparison and intervention. | Self-generation may be partial, distributed, implicit or externally supported; it is not creation from nothing. |
| P-05 | Reference growth can be studied separately from immediate task success.                                    | Measurement must distinguish retained capability from tool-enabled performance and temporary recall.            |
| P-06 | External interventions can change references and the methods by which references are generated.            | The existence of an intervention does not establish its quality, intent or long-term effect.                    |

Together these propositions motivate the developmental-action gap: a subject may need to act before it possesses an adequately qualified reference. The gap is a research construct, not a universal numerical quantity. Its operationalization must specify the decision, available evidence, time horizon, consequences and relevant capabilities.

## 3. Structural hypotheses

### S-01 — Explicit reference responsibilities

Representing recognitive, evaluative, generative, action, verification and evolutionary responsibilities separately may improve diagnosis of failures compared with an undifferentiated reference record. These responsibilities need not be separate physical trees or mutually exclusive modules.

Test on annotated reference failures with a flat record and a role-aware record containing the same evidence. Measure localization accuracy, annotation effort and repair success. A failure to improve localization at comparable cost, or persistent ambiguity between responsibilities, would challenge the proposed organization.

### S-02 — Directional comparison and differential organization

Two-Ways CCC, with explicit perspective translation, may recover consequential differences missed by a single directional comparison or scalar similarity score. Differential trees may make those differences locally actionable.

Use paired references with independently annotated correspondences, directional residuals and mapping uncertainties. Compare one-way matching, symmetric flat matching and bidirectional hierarchical comparison. Measure precision, recall, uncertainty calibration, downstream repair quality and cost. Separate the contribution of bidirectionality from hierarchy through ablation. Shared structure must not be treated as verified truth.

### S-03 — Conditional inheritance and local revision

Conditionally inheriting qualified common structures while revising consequential residuals may reduce requalification costs relative to rebuilding entire references, without increasing consequential errors.

Test across controlled context shifts, including shifts that invalidate formerly useful inherited nodes. Record false inheritance, rollback success, total verification effort and downstream outcomes. A local approach that systematically misses cross-node dependencies or increases harmful errors fails its intended qualification.

### S-04 — Decoupled intervention and qualification

Separating proposal, authorization, execution, verification and inheritance may improve intervention traceability and reduce unauthorized or poorly qualified persistent changes compared with a monolithic update mechanism.

Use synthetic intervention scenarios with seeded evidence conflicts, scope changes and authorization withdrawals. Compare audit completeness, unauthorized commits, valid intervention completion and operational burden. Safety constraints remain mandatory in both conditions; do not deliberately expose people to harmful interventions to create a control group.

### S-05 — Reusable method assets

Separately representing reference-generation, comparison and qualification methods may support conditional transfer and controlled method improvement beyond storing successful answers alone.

Compare answer reuse, reference reuse and method reuse on held-out task families. Track adaptation cost, applicability errors, retained provenance and performance. An apparent advantage limited to memorized tasks is not evidence of method transfer.

## 4. Empirical hypotheses and experimental interfaces

The following hypotheses are directional predictions, not promises. Their effect sizes and minimum meaningful differences must be specified before confirmatory testing. The six MVP identifiers correspond to the planned research roadmap.

### H-01 — Consequential residual localization (MVP-01)

**Prediction:** Role-aware reference representation improves identification of consequential missing or conflicting structures relative to a flat representation with equivalent information.

**Design:** Provide participants or algorithms with short decision cases containing known reference omissions and conflicts. Randomize presentation order or use matched cases; blind assessors to condition. Include ambiguous cases for which the appropriate result is uncertainty rather than forced localization.

**Primary outcome:** Correct localization of consequential residuals under a predefined rubric. Secondary outcomes: false positives, time, annotation burden and repair quality.

**Challenge condition:** No practically meaningful improvement at comparable cost, or increased false confidence in ambiguous cases. Links: S-01; SPEC-001.

### H-02 — Retained reference intelligence (MVP-02)

**Prediction:** Growth-oriented AI assistance produces better delayed, unaided performance on structurally related new tasks than answer-oriented assistance under a defined learning objective and comparable resource budget.

**Design:** Randomly assign consenting learners to answer-oriented AI, reference-oriented AI, method-oriented AI, or a conventional learning baseline where feasible. Use equivalent initial tasks, record prior knowledge and AI exposure, and administer immediate and delayed assessments. A proposed pilot interval is seven days, with a longer follow-up if feasible; these are design suggestions, not validated retention thresholds.

**Primary outcome:** Delayed performance on unseen tasks without the intervention AI. Secondary outcomes: explanation quality, independent verification, task time, assisted output quality and near/far transfer.

**Challenge condition:** Benefits disappear after controlling for prior competence and time-on-task, fail to transfer, or are accompanied by unacceptable burden. A useful answer-only mode for routine work is not thereby disqualified. Links: EX-006; SPEC-004.

### H-03 — Autonomous qualification of external references (MVP-03)

**Prediction:** AI assistance that teaches evidence and applicability qualification improves later recognition of misleading claims and acceptance of well-supported claims relative to AI verdicts alone.

**Design:** Use fictional advertisements and balanced information cases, including accurate claims, misleading claims, incomplete evidence and genuine uncertainty. Compare verdict-only assistance, explanation-based assistance and active qualification practice. Use new domains at follow-up and independent scoring. Do not expose participants to real financial or health risks.

**Primary outcome:** Balanced discrimination between supported and unsupported claims on held-out cases. Secondary outcomes: confidence calibration, source checking, recognition of uncertainty and ability to challenge an incorrect AI suggestion.

**Challenge condition:** Increased indiscriminate skepticism, dependence on AI verdicts, or no improvement on unfamiliar claims. Links: EX-005; SPEC-003.

### H-04 — Bidirectional comparison effectiveness and economy (MVP-04)

**Prediction:** Directional residual comparison with coarse-to-fine localization yields a better accuracy–resource trade-off than flat exhaustive comparison on suitably structured reference collections.

**Design:** Vary collection size, overlap, mapping ambiguity and residual density. Compare exhaustive matching, one-way retrieval, bidirectional flat matching and hierarchical Two-Ways CCC. Keep evidence access and hardware budgets comparable. Report results separately for each regime.

**Primary outcome:** Consequential residual recall at a matched computational budget, with precision and mapping uncertainty reported alongside it. Secondary outcomes: latency, memory, mapping cost and downstream repair errors.

**Challenge condition:** No advantage over simpler baselines, unacceptable missed residuals, or translation overhead that eliminates savings. Links: S-02; SPEC-002.

### H-05 — Collective reference co-growth (MVP-05)

**Prediction:** Explicitly distinguishing qualified common references, operational agreements, qualified local differences and open residuals improves group coordination while retaining useful minority evidence compared with a consensus-only workflow.

**Design:** Randomize teams to structured reference sharing or a conventional collaboration process. Use fictional planning tasks with distributed evidence, legitimate disagreements and changing constraints. Keep communication time comparable; analyze outcomes at the team level and account for clustering.

**Primary outcome:** Quality of group decisions under independently scored constraints. Secondary outcomes: retention of unique relevant evidence, coordination cost, participation, individual learning and ability to revise decisions after new evidence.

**Challenge condition:** Improved agreement without improved decision quality, suppression of minority evidence, or excessive coordination burden. Links: EX-004; BUSI and DSMEI as conceptual dependencies.

### H-06 — Recursive intervention method learning (MVP-06)

**Prediction:** Residual-driven local method variation with separate qualification improves performance on held-out intervention cases relative to a fixed method library, under comparable evaluation budgets.

**Design:** Start from the same intervention methods. Compare fixed reuse, unguided variation and residual-guided variation. Freeze held-out cases before method generation; use separate development and validation sets. Log all attempted variations, including failures. Apply identical authorization and safety gates.

**Primary outcome:** Qualified intervention success on unseen cases. Secondary outcomes: evaluation cost, regression frequency, method transfer, rollback and provenance completeness.

**Challenge condition:** Gains confined to development cases, higher harmful failure rates, or cost exceeding the benefit. Links: S-04, S-05; SPEC-003 and SPEC-004.

## 5. Cross-cutting measurement contract

| Construct                | Example observable                                                  | Important limitation                         |
|--------------------------|---------------------------------------------------------------------|----------------------------------------------|
| Assisted productivity    | Correct output per unit time or resource                            | Not a measure of retained intelligence       |
| Reference quality        | Evidence fit, applicability and calibrated uncertainty              | Rubrics require domain qualification         |
| Retention                | Delayed performance without intervention assistance                 | Does not imply permanent capability          |
| Transfer                 | Performance on novel tasks sharing a relevant structure             | Surface similarity may disguise memorization |
| Autonomous qualification | Independent checking, justified acceptance or rejection             | Disagreement alone is not competence         |
| Collective growth        | Shared decision quality and individual learning                     | Group output can hide unequal participation  |
| Evolutionary freedom     | Available alternatives, revisability, agency and future opportunity | Multidimensional and partly normative        |

Record baseline, task context, assistance mode, model/version where applicable, resource use, evidence sources, missing observations and assessment conditions. Report both absolute outcomes and changes from baseline. Preserve uncertainty and individual variation rather than compressing every result into a single intelligence score.

The six reference responsibilities can guide assessment rubrics. The seven-dimensional Developmental Opportunity Profile (access, comprehension, applicability, verification, transfer, contribution, agency) and eight-dimensional Evolutionary Freedom Qualification Profile (subject preservation, qualified capability, retained intelligence, agency, revisability, alternative access, collective contribution, future opportunity) provide additional descriptive lenses. They are proposed profiles, not validated psychometric scales.

## 6. Dual-outcome evaluation

ERRI distinguishes productivity and reference growth. An intervention can improve either, both or neither. A productivity gain with reduced retained competence is a possible trade-off, not automatically a failure in every context; a learning gain with temporary productivity cost may be appropriate when learning is the agreed goal.

Test the proposed mutual reinforcement mechanism longitudinally: whether productivity gains create usable time and resources for learning, and whether qualified reference growth improves later productivity. Measure these links separately, including cases in which saved time is not available to the subject. Short-term correlation does not establish a historical or causal feedback loop.

## 7. Experimental integrity and qualification

Pilot studies should establish feasibility, rubric reliability and plausible effect sizes before confirmatory studies. Determine sample size from the intended effect, variance and design, not from an arbitrary universal target. Preregister primary outcomes, meaningful effect thresholds, exclusion rules and analysis plans where appropriate. Report effect sizes and uncertainty intervals, missing data, attrition and negative results. Distinguish exploratory from confirmatory analysis and account for multiple comparisons when making joint claims.

For human studies, obtain appropriate consent and ethics review where required. Protect personal reference records, permit withdrawal, avoid consequential real-world manipulation, and use accessible alternatives. Independent assessors should be blinded when practical. Record contamination between conditions and model drift. Equalize resources where possible; otherwise report the difference and interpret it as part of the intervention.

A result can be supported within scope, challenged, inconclusive, or not tested. Statistical non-significance alone is not proof of equivalence or absence. A practically meaningful negative result or a reproducible counterexample should trigger scope revision rather than retrospective redefinition of success.

## 8. MTE and MET as distinct research responsibilities

**MTE — Minimal Threshold Evolution** motivates examining whether qualified local changes can lower entry, execution, qualification or inheritance costs. Lower entry costs must not be confused with lower evidence standards. Measure the entire threshold profile and identify costs shifted to other subjects or later stages.

**MET — Method Evolution and Transfer** motivates studying whether methods themselves can be generated, executed, independently verified, conditionally inherited and transferred. A successful local reference update is not sufficient evidence of method evolution. Persistent method assets, context adaptation and changes to model parameters must be distinguished.

Both are research mechanisms whose advantages depend on task structure, constraints and validation. Neither is an assumption that every incremental change is beneficial.

## 9. Normative commitments and historical hypotheses

N-01: AI should help expand equitable opportunities to acquire and grow intelligence, not merely supply answers or concentrate intellectual authority.

N-02: Reference interventions should preserve subject agency, qualified alternatives and the ability to revise inherited references.

N-03: Collective intelligence should support cooperation without requiring unnecessary uniformity of belief.

N-04: Research knowledge should be shared in accessible forms that allow later participants to question, reproduce and extend it.

The proposed AI-enabled re-enlightenment is a historical possibility and a normative aspiration, not a demonstrated inevitable trajectory. Its empirical components include access, affordability, learning outcomes, distribution of benefits, institutional constraints and the prevalence of manipulative interventions. These require evidence beyond the six local MVPs. No small laboratory study can establish a civilization-wide transformation.

## 10. Claim maintenance and open research relay

Each study should return a compact record containing claim ID, version, tested scope, baseline, intervention, outcome, uncertainty, adverse effects, evidence location, counterexamples and recommended revision. Keep the original claim accessible and record changes as a lineage. A revised claim should explain what was inherited, what changed and why. Unresolved differences are research assets, not defects to conceal.

The next research companion, [BASELINES-AND-RELATED-THOUGHTS.md](BASELINES-AND-RELATED-THOUGHTS.md), will situate ERRI alongside established work on bounded rationality, learning, scaffolding, distributed cognition and adaptive systems. The planned [MVP-VALIDATION-ROADMAP.md](MVP-VALIDATION-ROADMAP.md) will organize implementation priorities. See also [GUIDING-PRINCIPLES-AND-HIGH-WATER-MARKS.md](GUIDING-PRINCIPLES-AND-HIGH-WATER-MARKS.md), [SPEC-002](../specs/SPEC-002-Two-Ways-Reference-Comparison-and-Residual-Localization.md), [SPEC-003](../specs/SPEC-003-Reference-Intervention-and-Qualification-Protocol.md) and [SPEC-004](../specs/SPEC-004-AI-Assisted-Reference-Growth-Evaluation.md). Relative links refer to the planned repository layout and require verification at release.

## 11. Christmas Eve reflection

The most valuable legacy of a research proposition may be the intelligence it enables others to grow, including the intelligence to discover that the proposition was incomplete or mistaken.

*Share the reference, expose its residuals, make its claims testable, and leave the next generation free to surpass it.*
