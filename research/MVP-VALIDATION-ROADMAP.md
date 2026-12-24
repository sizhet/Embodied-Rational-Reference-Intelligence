# ERRI — MVP Validation Roadmap

**Embodied Rational Reference Intelligence**  
**Version:** v0.1.0 \| **Date:** December 24, 2026  
**Status:** Proposed implementation and validation roadmap; no experimental results are claimed.

## 1. Purpose

ERRI investigates how developmentally bounded embodied subjects generate, qualify, use, inherit and grow rational reference systems while facing unavoidable action. Its engineering ambition is not to build a universal rationality engine. It is to make selected reference intelligence responsibilities explicit enough to be examined, compared, tested and improved.

This roadmap translates the conceptual papers, examples and four specifications into six independently approachable minimum viable products (MVPs). A student, educator, engineer or community research group should be able to contribute to one MVP without implementing the entire architecture.

A working prototype establishes feasibility, not scientific superiority. Each MVP therefore has two separate acceptance layers: functional acceptance and comparative research validation. Negative findings are legitimate research assets.

## 2. Shared implementation contract

Use the logical structures proposed in [SPEC-001](../specs/SPEC-001-Embodied-Reference-System-Model.md), [SPEC-002](../specs/SPEC-002-Two-Ways-Reference-Comparison-and-Residual-Localization.md), [SPEC-003](../specs/SPEC-003-Reference-Intervention-and-Qualification-Protocol.md) and [SPEC-004](../specs/SPEC-004-AI-Assisted-Reference-Growth-Evaluation.md). These are proposed interfaces, not mandatory storage formats.

A minimal implementation may use Markdown, CSV, JSON, SQLite or ordinary spreadsheets. Introduce an LLM, graph database or vector index only when it serves a demonstrated responsibility. No particular model provider is required.

Each experiment should preserve the following logical records:

| Record              | Minimum responsibility                                                                           |
|---------------------|--------------------------------------------------------------------------------------------------|
| Subject and context | Pseudonymous identity, goal, developmental context and constraints                               |
| Reference snapshot  | Versioned reference nodes, roles, applicability and evidence links                               |
| Comparison          | Scope, directional mappings, common structure, residuals and unknown coverage                    |
| Intervention        | Candidate method, authorization, qualification and execution scope                               |
| Outcome             | Immediate task result, reference change, retention, transfer and external effects where relevant |
| Method lineage      | Method version, parent, variation, evaluation and inheritance decision                           |

The six reference responsibilities are Recognitive, Evaluative, Generative, Action, Verification and Evolutionary. They are functional roles, not a requirement for six separate physical trees.

An illustrative experiment envelope follows. Field names are local adapter choices; map them to the specifications before claiming interoperability.

``` yaml
experiment_id: ERRI-PILOT-001
mvp_id: MVP-01
hypothesis_id: H-01
protocol_version: 0.1.0
subject_context_ref: context-001
reference_versions: [ref-a-v1, ref-b-v1]
method_version: compare-v1
baseline_version: checklist-v1
resource_budget: {minutes: 30}
consent_scope: synthetic-data-only
outcome_refs: []
status: planned
```

## 3. Roadmap and dependency structure

| MVP    | Research target                        | Primary dependency | Initial deliverable                             |
|--------|----------------------------------------|--------------------|-------------------------------------------------|
| MVP-01 | Consequential residual localization    | SPEC-001           | Annotated reference pairs and comparator        |
| MVP-02 | Retained reference intelligence        | SPEC-004           | Controlled learning task and delayed assessment |
| MVP-03 | Autonomous qualification               | SPEC-003           | Claim qualification worksheet and test cases    |
| MVP-04 | Bidirectional comparison and economy   | SPEC-002           | Exhaustive and staged comparators               |
| MVP-05 | Collective reference co-growth         | SPEC-001/002/003   | Small-team reference workspace                  |
| MVP-06 | Recursive intervention method learning | SPEC-003/004       | Versioned method registry and replay harness    |

MVP-01 and MVP-04 can share reference-pair fixtures. MVP-02 and MVP-03 can run independently with simple worksheets. MVP-05 can inherit comparison and qualification interfaces from earlier work. MVP-06 can begin with synthetic replay before consuming evidence from human studies. These are optional reuse pathways, not a rigid waterfall.

## 4. MVP-01 — Consequential Residual Localization

**Hypothesis:** H-01. Structured reference comparison may help locate consequential differences more reliably than an unstructured checklist under comparable resources.

**Minimum input:** Two reference snapshots about a common decision, a declared comparison perspective, and an independently annotated set of consequential differences. Begin with synthetic cases derived from [EX-002](../examples/EX-002-An-Individual-Who-Must-Make-a-Decision.md), such as choosing between training opportunities with different cost, timing and applicability constraints.

**Implementation:** Represent claims and constraints as typed nodes. Align comparable nodes by role, meaning and context. Record common structures and directional residuals. Classify residuals as missing structure, empirical conflict, applicability difference, purpose or value difference, translation uncertainty, or jointly open question. The final category is a shared knowledge gap rather than a directional disagreement. Rank residuals by relevance to the declared decision, preserving the reason for each ranking.

**Output:** A residual report with source node identifiers, coverage status, evidence, type, consequence and uncertainty. Do not treat unsearched nodes as confirmed missing nodes.

**Baselines:** Manual flat checklist; direct textual comparison; optionally an LLM given the same evidence and budget without the explicit reference structure.

**Metrics:** Precision and recall against adjudicated consequential residuals, missed high-consequence residuals, false conflict rate, reviewer time and annotation agreement. Use separate cases for tuning and evaluation.

**Functional acceptance:** Every reported residual is traceable to input evidence or explicitly marked as unresolved; common structure is not labeled true merely because both references contain it.

**Challenge condition:** No practically meaningful improvement over a competitive baseline, or increased high-consequence misses. Investigate whether representation overhead, poor mappings or the importance-ranking method explains the result.

**Relay asset:** A small annotated reference-pair collection and reusable residual classification rubric.

## 5. MVP-02 — AI Assistance and Retained Reference Intelligence

**Hypothesis:** H-02. Reference- and method-oriented AI assistance may improve delayed retention and transfer relative to answer-only assistance under specified learning conditions.

**Minimum input:** A low-risk task family, baseline competence assessment, assistance scripts and parallel assessment forms. Use the spreadsheet scenario in [EX-006](../examples/EX-006-From-AI-Answers-to-Growing-Human-Intelligence.md): selecting an appropriate denominator, checking missing values and interpreting grouped counts.

**Implementation:** Compare answer-oriented assistance with reference-oriented assistance and method-oriented assistance. Include a competent conventional tutoring baseline when feasible. Assign participants randomly where practical, stratify by prior skill, and keep access to task evidence comparable. Record actual time and interaction effort rather than assuming equal cost.

**Output:** Separate records for assisted task performance, immediate unaided understanding, delayed retention and novel-task transfer. Also assess the ability to select and verify external assistance in a distinct tool-enabled task.

**Metrics:** Task accuracy, completion time, explanation rubric, delayed score, near and far transfer, confidence calibration, participant burden and agency. A seven-day delay is an illustrative pilot choice, not a validated optimum. Use equivalent rather than identical assessment items to reduce memorization effects.

**Functional acceptance:** The prototype records assistance mode and distinguishes assisted output from unaided performance. Assessment rubrics are defined before outcome inspection.

**Challenge condition:** No retained or transferable benefit, unacceptable effort, or inferior performance on meaningful tasks. Report productivity and learning trade-offs rather than collapsing them into one score.

**Relay asset:** Reusable learning tasks, assistance scripts, scoring rubrics and anonymized aggregate findings.

## 6. MVP-03 — Recognizing and Qualifying External Reference Interventions

**Hypothesis:** H-03. Explicit qualification practice may improve a subject’s ability to evaluate unfamiliar external references without indiscriminately rejecting useful information.

**Minimum input:** Fictional or safely curated advertisements and informational claims with a documented evidence basis, including well-supported, unsupported, misleading-by-omission and genuinely uncertain examples. Use [EX-005](../examples/EX-005-Recognizing-Misleading-Reference-Interventions.md) as a scenario seed.

**Implementation:** Identify the target reference responsibility and the proposed change. Compare claims with evidence and subject context. Apply the eight-dimensional qualification profile: Evidence Quality, Understanding, Alternatives, Verification, Subject Agency, Reversibility, Evolutionary Freedom and External Effects. Distinguish unknown evidence from evidence of falsity. Generate a proportionate verification action or defer judgment. Allow participants to reject the AI’s proposed qualification.

**Baselines:** Conventional fact-checking checklist, source comparison and direct AI fact-checking with equivalent evidence access.

**Metrics:** Correct acceptance and rejection, false rejection of qualified claims, uncertainty calibration, identification of missing applicability conditions, independent transfer to unfamiliar claims, time and perceived autonomy.

**Functional acceptance:** A decision has evidence links, unresolved questions and a reasoned qualification status. Mandatory privacy and authorization gates cannot be overridden by a high aggregate score.

**Challenge condition:** Increased generalized distrust, dependence on AI verdicts, or no improvement in independent qualification. Such outcomes count against the intended developmental benefit.

**Relay asset:** A balanced claim bank and an adaptable qualification worksheet. Avoid publishing harmful personal information or deceptive material without appropriate context.

## 7. MVP-04 — Two-Ways CCC and Computational Economy

**Hypothesis:** H-04. Directional comparison and staged candidate localization may improve coverage or reduce computation relative to competitive comparison methods, subject to explicit accuracy constraints.

**Minimum input:** Versioned reference pairs at increasing sizes, known correspondences, partial overlaps, conflicting evidence and asymmetric mappings. Include adversarial cases with similar wording but different meanings, and different wording with equivalent meanings.

**Implementation:** Build an exhaustive pairwise comparator as a small-scale oracle candidate, independently checking its semantic decisions. Build a single-direction comparator and a two-direction staged comparator. The latter performs inexpensive candidate localization followed by fine comparison and organizes residuals into a differential tree. Caller-Side Mapping records the caller’s translation responsibility and uncertainty. Per-Node Intelligence permits different local comparison methods.

``` text
for direction in [A_to_B, B_to_A]:
    candidates, coverage = localize(source, target, budget)
    matches, unresolved = compare_finely(candidates)
    record_directional_results(matches, unresolved, coverage)
reconcile_common_structure_without_assuming_truth()
organize_residuals_by_role_and_granularity()
return report_without_mutating_source_references()
```

**Metrics:** Correspondence precision and recall, directional residual recall, false exclusions, coverage, runtime, memory, model calls and human review cost. Report scaling curves and accuracy-cost trade-offs rather than a single speedup figure.

**Functional acceptance:** Both directions are recorded; uncertain translation and incomplete search remain visible; no reference mutation occurs during comparison. Compare all methods on identical fixtures and report resource accounting.

**Challenge condition:** Staged filtering loses consequential residuals beyond a predeclared tolerance, or the additional directional computation provides no meaningful benefit. A simple exhaustive method may remain preferable for small inputs.

**Relay asset:** Comparator interface, benchmark fixtures, error traces and per-node method candidates.

## 8. MVP-05 — Individual and Collective Reference Co-Growth

**Hypothesis:** H-05. Explicit shared and local reference structures may improve coordination and preservation of relevant minority evidence compared with ordinary shared-document workflows.

**Minimum input:** A small team and a low-risk planning task, such as the library program in [EX-004](../examples/EX-004-A-Team-Growing-Its-Collective-Reference.md). A team of three to five is an illustrative feasibility unit, not a statistically sufficient sample.

**Implementation:** Collect individual reference snapshots before discussion. Use bidirectional comparison to construct a shared workspace with Qualified Common Reference, Operational Agreement, Qualified Local Difference and Open Residual. Record who owns each local concern and who may authorize changes. Execute a reversible planning trial, then collect both group and individual post-task references.

**Baselines:** Facilitated team discussion, shared documents and ordinary decision logs. Use multiple independent teams or appropriately counterbalanced tasks for comparative studies; account for clustering and carryover.

**Metrics:** Decision quality under a predeclared rubric, coordination effort, relevant minority evidence retained, unresolved risks, individual understanding and transfer, participation distribution and perceived agency.

**Functional acceptance:** Local differences survive shared-reference construction; operational agreement does not imply belief agreement; members can inspect and challenge changes affecting them.

**Challenge condition:** Increased coordination burden without benefit, suppressed dissent, or improved group output accompanied by deterioration in individual understanding or agency.

**Relay asset:** A lightweight shared-reference workspace and group decision protocol. BUSI and DSMEI offer conceptual extensions, not required integrations.

## 9. MVP-06 — Recursive Intervention Method Learning

**Hypothesis:** H-06. Residual-driven local method variation and conditional inheritance may improve intervention performance on held-out tasks relative to a fixed method at comparable resources.

**Minimum input:** A small library of intervention methods, versioned contexts, execution traces, qualification gates and outcome rubrics. Start with synthetic cases or replay of consented, de-identified records. Do not experiment on consequential live decisions in the initial MVP.

**Implementation:** Separate method generation, execution and verification. Diagnose a failure residual; propose a bounded variation; qualify the candidate; execute it in a sandbox; evaluate it on development and held-out cases; inherit only under supported applicability conditions. Preserve the parent and rejected branches. Repeated access to a held-out set converts it into development data, so refresh the final evaluation set when necessary.

``` text
parent = select_qualified_method(context)
residual = diagnose_failure(parent, development_trace)
candidate = propose_local_variation(parent, residual)
if not qualify(candidate, context):
    archive_rejection(candidate)
else:
    result = execute_in_sandbox(candidate)
    evidence = verify_against_baselines(result, held_out_cases)
    if meets_predeclared_gates(evidence):
        register_conditional_child(parent, candidate, evidence)
    else:
        retain_parent_and_record_residual()
```

**Baselines:** Fixed method, manual revision, and budget-matched non-residual-guided variation where feasible.

**Metrics:** Held-out improvement, regression frequency, cost per qualified improvement, transfer to new contexts, lineage traceability and rollback reliability. Count unsuccessful trials in the resource budget.

**Functional acceptance:** Candidate generation cannot authorize its own deployment; parent versions remain recoverable; all inherited changes carry evidence and scope.

**Challenge condition:** Overfitting, uncontrolled proliferation, untraceable changes, or no advantage over ordinary method revision. No automatic claim of model-parameter learning is implied by persistent method-asset updates.

**Relay asset:** A versioned method registry, replay harness and failed-variation archive.

## 10. Common validation and qualification rules

Before comparative evaluation, declare the population or fixture domain, comparison unit, primary outcome, baseline, resource budget, practically meaningful effect, tolerable regression, exclusions and stopping rule. Pilot sizes and numerical gates should be selected according to feasibility, uncertainty and consequences; this roadmap deliberately does not prescribe universal cutoffs.

Report denominators, missing observations, effect sizes and uncertainty intervals where appropriate. Small feasibility pilots should not be presented as conclusive efficacy studies. Use blinded or independent assessment where feasible, document disagreement, and avoid treating an LLM judge as unquestionable ground truth. Human research requires appropriate consent, privacy protections and any applicable institutional review. Participants must be able to withdraw without penalty.

Maintain two independent outcome families: productivity and reference intelligence growth. Use the Developmental Opportunity Profile and Evolutionary Freedom Qualification Profile from SPEC-004 to contextualize outcomes. An improvement in speed cannot compensate for a failed mandatory authorization or safety gate. Do not impose unnecessary unaided testing on people whose ordinary functioning depends on assistive technology; define accessible, meaningful assessment conditions.

## 11. Suggested implementation sequence

| Stage                    | Work                                                  | Exit evidence                                            |
|--------------------------|-------------------------------------------------------|----------------------------------------------------------|
| A — Fixtures             | Build small synthetic reference pairs and claim cases | Inspectable inputs, expected outputs and scope           |
| B — Structural prototype | Implement MVP-01 and a minimal MVP-04 comparator      | Traceable outputs and regression tests                   |
| C — Learning feasibility | Pilot MVP-02 and MVP-03 with appropriate safeguards   | Usable rubrics, burden and uncertainty records           |
| D — Collective trial     | Pilot MVP-05 with a reversible team task              | Shared/local reference history and outcome records       |
| E — Method evolution     | Run MVP-06 in sandbox or replay                       | Qualified lineage, failed branches and rollback tests    |
| F — Replication          | Independent reruns and stronger baselines             | Reproducible reports, limitations and revised hypotheses |

These stages express a suggested order, not a schedule or commitment. A contributor can begin at any stage for which the necessary inputs and safeguards exist.

## 12. MTE, MET and recursive research growth

MTE means **Minimal Threshold Evolution**. Lower the entry, execution, qualification and inheritance costs of useful local experiments without weakening evidence requirements. A spreadsheet prototype may be the most appropriate first implementation. Measure whether the reduced threshold actually enables participation and reliable growth.

MET means **Method Evolution and Transfer**. Preserve methods as versioned assets distinct from the references they operate on. Learn from failed comparisons, interventions and evaluations. Transfer only under explicit applicability conditions and test for negative transfer.

The roadmap itself should evolve through the same mechanism: localize a research residual, propose a revision, test its consequences and preserve the previous version. A failed MVP may improve the next research method even when it fails to improve the target capability.

## 13. Minimum contribution package

A relay contribution need not be a complete software product. Submit a short README with the MVP and hypothesis identifiers; a reproducible input fixture or ethically shareable data description; method and baseline versions; run instructions; outcome records; limitations; and one open residual for the next contributor. Publish only material for which sharing is authorized. If raw data cannot be shared, provide synthetic fixtures and aggregate results where safe.

Suggested local organization (optional):

``` text
mvp-XX/
  README.md
  fixtures/
  methods/
  tests/
  results/
  OPEN-RESIDUALS.md
```

Keep exploratory results separate from confirmatory results. Record software and model versions, prompts when shareable, random seeds where relevant, and dependencies. Report what was not tested. Link findings back to [Claims and Testable Hypotheses](CLAIMS-AND-TESTABLE-HYPOTHESES.md), [Guiding Principles and High-Water Marks](GUIDING-PRINCIPLES-AND-HIGH-WATER-MARKS.md) and [Baselines and Related Thoughts](BASELINES-AND-RELATED-THOUGHTS.md).

## 14. Open research relay

The six MVPs do not establish that ERRI is superior to existing methods, nor that AI inevitably produces human re-enlightenment. They provide concrete ways to investigate selected mechanisms that might make reference intelligence growth more accessible. Longitudinal, cross-cultural and institutional studies would be necessary before drawing broader conclusions.

Future contributors are invited to simplify the proposed structures, identify conditions under which existing methods outperform them, and develop new methods where genuine residuals remain. The companion [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md) is the planned destination for unresolved questions and extensions. Repository links are intended relative paths and should be checked before release.

*Begin with a small intelligence responsibility, verify what it contributes, preserve what can be inherited, and leave the next researcher a lower threshold from which to grow.*

------------------------------------------------------------------------

Christmas Eve, December 24, 2026 — dedicated to the pioneers who make the growth of intelligence more accessible to others.
