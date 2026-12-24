# SPEC-001 — Embodied Reference System Model

**Project:** Embodied Rational Reference Intelligence (ERRI)  
**Version:** v0.1.0  
**Status:** Proposed research specification — not an empirically validated standard  
**Date:** December 24, 2026

## 1. Purpose

An embodied subject must act while its intelligence remains developmentally bounded. Its references are therefore neither complete descriptions of reality nor permanently fixed rules. They are evolving resources through which it recognizes situations, evaluates possibilities, generates alternatives, acts, verifies results, and learns.

This specification defines a lightweight representation of such resources. Its purpose is to make reference intelligence inspectable, comparable, conditionally inheritable, and revisable without prescribing a particular database, learning architecture, or theory of human cognition.

The model supports individual subjects, teams, and artificial intelligence units. Representing these through a common interface does not imply that their embodiment, rights, values, or learning mechanisms are identical.

## 2. Design principles

- Subject-centered: a reference is interpreted relative to a subject, purpose, and context.
- Developmentally bounded: incomplete knowledge and unresolved questions are legitimate states.
- Functional separation: generation, execution, and verification are distinct responsibilities.
- Local growth: changes may be made to a node or branch without replacing an entire reference system.
- Conditional inheritance: inherited intelligence retains its applicability conditions and provenance.
- Evidence-sensitive: agreement, confidence, and empirical qualification are distinct.
- Evolutionary freedom: alternative references, dissent, revision, and recovery remain possible.
- Implementation neutrality: a notebook, relational database, graph, or hybrid AI system may implement the same logical interface.

The keywords MUST, SHOULD, and MAY express proposed implementation requirements, not claims about universal human behavior.

## 3. Logical entities

| Entity | Responsibility |
|---|---|
| Subject | Identifies the reference holder and its relevant capabilities and constraints |
| Developmental Context | Describes the current task-relative stage and available resources |
| Reference System | Organizes reference nodes for a purpose and scope |
| Reference Node | Represents a locally inspectable unit of reference intelligence |
| Evidence | Records observations, sources, tests, or arguments |
| Residual | Records a difference, uncertainty, or unresolved question |
| Method | Describes a reusable procedure for generating, comparing, or qualifying references |
| Qualification | Records a scoped judgment and its supporting evidence |
| Evolution Event | Records a proposed or committed change and its lineage |

A subject MAY hold several reference systems simultaneously. A system MAY contain competing branches. A group system is a separately governed asset, not an automatic union of member systems.

## 4. Subject and developmental context

A subject record MUST have a stable identifier and a subject type. A developmental context SHOULD describe task-specific capabilities, goals, constraints, available assistance, and known uncertainties. It MUST NOT be interpreted as a universal ranking of the subject's intelligence.

```yaml
subject_id: subject-01
subject_type: individual
context_id: context-01
purpose: evaluate a learning opportunity
capabilities:
  - compare published course descriptions
constraints:
  - limited weekly study time
available_assistance:
  - peer advice
  - AI assistant
known_uncertainties:
  - applicability of advertised outcomes
```

This example is fictional. Personal information SHOULD be minimized. A system MUST distinguish subject-provided facts from externally inferred attributes. Sensitive attributes are not required for this model.

## 5. Six reference responsibilities

| Role | Question | Example |
|---|---|---|
| Recognitive | What is the situation? | Identify available evidence and current constraints |
| Evaluative | What matters and how is it assessed? | Compare cost, relevance, and evidence quality |
| Generative | What alternatives can be produced? | Generate a trial learning plan |
| Action | What can be done under current conditions? | Execute a bounded trial |
| Verification | What happened and what does it support? | Test retained understanding |
| Evolutionary | What should be revised or learned? | Improve the comparison method |

These are functional roles, not six mandatory physical trees. A node MAY serve several roles if those roles are explicitly identified. An implementation SHOULD allow a role to be absent or incomplete rather than inventing content to fill it.

## 6. Reference system and node representation

A reference system can be represented abstractly as:

`R(s,c,t) = (N, L, E, D, M, Q, H)`

where `s` is the subject, `c` the context, `t` a version or time, `N` nodes, `L` typed links, `E` evidence, `D` residuals, `M` methods, `Q` qualifications, and `H` evolution history. This is a logical tuple, not a claim that human references are literally stored in this form.

Minimum node fields:

| Field | Requirement | Meaning |
|---|---|---|
| node_id | MUST | Stable logical identity |
| revision | MUST | Immutable revision identifier |
| roles | MUST | One or more of the six responsibilities |
| content | MUST | Statement, rule, procedure, or structured reference |
| scope | MUST | Context and applicability boundaries |
| provenance | MUST | Origin or explicit unknown origin |
| evidence_ids | SHOULD | Supporting or challenging evidence |
| qualification_ids | SHOULD | Scoped qualification records |
| method_ids | MAY | Associated generation or evaluation methods |
| links | MAY | Typed relationships to other nodes |

```yaml
node_id: ref-017
revision: 1
roles: [evaluative, verification]
content:
  kind: rule
  statement: Test whether a learning resource supports independent reuse.
scope:
  purpose: evaluate a short learning activity
  exclusions: [formal certification decisions]
provenance:
  origin: subject_proposal
  source_id: subject-01
evidence_ids: []
qualification_ids: [qual-017-1]
method_ids: [method-trial-01]
links: []
```

A missing evidence list does not imply falsehood; it means no evidence is registered here. A node is not automatically qualified merely because it is structurally well formed.

## 7. Evidence and qualification

Evidence records SHOULD include source, acquisition method, date or version, relevant context, limitations, and a reference to the underlying artifact when available. Evidence may support, challenge, or leave a claim unresolved. A source's assertion and independently verified evidence MUST remain distinguishable.

Qualification is a separate record:

```yaml
qualification_id: qual-017-1
node_ref: ref-017@1
status: candidate
scope: short learning activity
basis: proposed criterion; no outcome evidence yet
supporting_evidence: []
challenging_evidence: []
review_trigger: completion of bounded trial
```

Suggested qualification states are `candidate`, `under_review`, `conditionally_qualified`, `qualified`, `challenged`, and `rejected`. Qualification is scoped and revisable; `qualified` does not mean universally true. Operational activation is a separate state (`inactive`, `trial`, `active`, `retired`). A qualified node may be inactive, and a candidate may be used in a clearly bounded, low-risk trial.

For consequential actions, applicable safety and authorization constraints MUST be checked independently. Confidence scores, when used, SHOULD retain their meaning and uncertainty rather than masquerading as evidence.

## 8. Links and differential organization

Suggested link types include `supports`, `challenges`, `depends_on`, `specializes`, `alternative_to`, `derived_from`, and `uses_method`. Dependency links SHOULD be distinguishable from evidential links. A hierarchical differential tree MAY provide a local view over a richer graph.

A differential branch records a base revision, local changes, applicability conditions, and unresolved dependencies. Shared structure can be reused without requiring all branches to agree. A change to a base MUST NOT silently qualify its descendants. Affected descendants SHOULD be marked for review where their dependencies are material.

## 9. Residual representation

Residuals are resources for inquiry, not automatic instructions to eliminate differences. Following ERRI-009, the initial taxonomy is:

- Missing Structure
- Empirical Conflict
- Applicability Difference
- Purpose or Value Difference
- Translation Uncertainty
- Jointly Open Question

```yaml
residual_id: res-021
left_ref: ref-017@1
right_ref: external-ref-03@2
comparison_context: evaluating learning outcomes
kind: applicability_difference
status: open
statement: Advertised completion rates do not establish independent reuse.
impact: material_to_current_decision
candidate_method: method-trial-01
```

A jointly open question MAY have no matching node on either side. A translation uncertainty MUST NOT be treated as a confirmed empirical conflict. SPEC-002 defines the proposed Two-Ways CCC comparison interface.

## 10. Methods as independent intelligence assets

A method record SHOULD specify its purpose, inputs, applicability conditions, procedure, expected outputs, validation criteria, known limitations, and lineage. A method may generate references, compare them, qualify them, or guide interventions.

```yaml
method_id: method-trial-01
revision: 1
purpose: evaluate independent reuse after learning
inputs: [learning_task, unfamiliar_transfer_task]
procedure:
  - complete a bounded learning activity
  - attempt an unfamiliar task without answer assistance
  - record performance and explanation
validation: compare against a predeclared criterion
limitations: one trial does not establish general competence
status: candidate
```

A successful reference does not automatically validate the method that produced it. Method qualification requires evidence appropriate to the intended reuse scope. MET (Method Evolution and Transfer) concerns the learning, evolution, and transfer of these method assets.

## 11. Evolution events and conditional inheritance

Reference changes MUST preserve provenance and the identity of the previous revision. Suggested operations are propose, branch, inherit, revise, qualify, activate, challenge, retire, and restore.

```yaml
event_id: event-041
operation: revise
base_ref: ref-017@1
candidate_ref: ref-017@2
reason: transfer test revealed a limitation
residual_ids: [res-021]
evidence_ids: [evidence-trial-01]
status: proposed
```

Inheritance MUST record source revision and target applicability. A rollback restores a reference configuration, not necessarily the real-world consequences of its previous use. Historical records SHOULD remain auditable subject to privacy and retention requirements.

MTE (Minimal Threshold Evolution) motivates investigating low-cost, feasible local steps of growth. It does not imply that the smallest change is always best or that lowering an entry threshold justifies lowering a qualification standard.

## 12. Individual and collective reference systems

A collective reference system SHOULD distinguish four structures:

| Structure | Responsibility |
|---|---|
| Qualified Common Reference | Shared, scoped, evidence-qualified intelligence |
| Operational Agreement | A temporary basis for coordinated action |
| Qualified Local Difference | A legitimate difference retained with its scope |
| Open Residual | An unresolved question or disagreement |

A collective record SHOULD identify contributors, decision authority, review conditions, and the scope of consent. A majority decision is not evidence of empirical truth. A member's private reference system MUST NOT be copied into the group asset without appropriate authorization.

This interface supports Bottom-Up cooperation in Brain Unit Society Intelligence (BUSI) and perspective translation in Dual-System Mountain-Echo Intelligence (DSMEI). Cross-system mappings SHOULD be treated as versioned, uncertain assets rather than assumed semantic equivalences.

## 13. Minimal operational loop

```text
load subject context and active reference revision
recognize situation and relevant evidence
identify material residuals
propose a local reference or method change
check scope, authority, safety and dependencies
if eligible for a bounded trial:
    execute trial and collect outcome evidence
    qualify the candidate against declared criteria
    commit a new revision if acceptance conditions hold
else:
    retain candidate or defer for review
record unresolved residuals and method-learning opportunities
```

Generation, execution, and verification SHOULD be separately logged. A system MUST NOT promote a candidate merely because the generator endorses its own output. High-risk changes require appropriate external review rather than automatic activation.

## 14. Worked miniature example

A learner initially judges a spreadsheet tutorial by completion speed. An AI assistant proposes an additional criterion: independent transfer to a new dataset. The learner contributes a constraint the assistant did not know: only twenty minutes are available.

The initial speed criterion remains valid for immediate productivity. The transfer criterion is added as a candidate for retained intelligence. A short trial is designed around the available time. The learner completes a new task without answer assistance and records both correctness and explanation quality.

If the trial supports the new criterion, it can be conditionally qualified for similar learning tasks. If the learner cannot transfer the method, the residual remains open. Neither outcome proves a universal educational theory. The original criterion, new branch, trial evidence, and method revision remain separately inspectable.

This example illustrates how assisted productivity and retained intelligence can be represented without collapsing them into a single score.

## 15. MVP acceptance checks

A minimal implementation should pass the following functional tests using synthetic or consented data.

| Test | Expected behavior |
|---|---|
| T01 — Create | Store a scoped candidate node with provenance |
| T02 — Compare | Preserve directional residuals and uncertain mappings |
| T03 — Branch | Create a local revision without mutating its base |
| T04 — Qualify | Record evidence and scope separately from activation |
| T05 — Inherit | Retain source revision and target conditions |
| T06 — Challenge | Flag material dependent nodes for review |
| T07 — Restore | Recover a prior reference configuration |
| T08 — Collective | Retain dissent alongside operational agreement |
| T09 — Method | Version a method independently of its outputs |
| T10 — Privacy | Prevent unauthorized transfer of private reference assets |

Passing these checks establishes structural functionality only. It does not demonstrate improved reasoning, learning, or human evolutionary freedom. Those outcomes require separate evaluation under SPEC-004.

## 16. Implementation boundaries and research relay

A first MVP may use YAML or JSON records and a simple local store. SQL tables, graph indexes, or AI-assisted extraction may be added when justified by measured needs. The examples above are illustrative records, not a complete machine-readable schema. No implementation or benchmark is claimed in this release.

Open questions include how to choose node granularity, how to qualify uncertain semantic mappings, how to measure the cost of local versus global revision, how to maintain dependencies incrementally, and how to distinguish retained human capability from AI-assisted performance. These questions should remain explicit research assets rather than being hidden behind premature architectural commitments.

## 17. Related ERRI assets

- [ERRI-003 — Self-Generation of Rational Reference Systems](../papers/ERRI-003-Self-Generation-of-Rational-Reference-Systems.md)
- [ERRI-005 — Growing Individual and Collective Rational References](../papers/ERRI-005-Growing-Individual-and-Collective-Rational-References.md)
- [ERRI-009 — Two-Ways Reference Residuals and Autonomous Reference Growth](../papers/ERRI-009-Two-Ways-Reference-Residuals-and-Autonomous-Reference-Growth.md)
- [EX-006 — From AI Answers to Growing Human Intelligence](../examples/EX-006-From-AI-Answers-to-Growing-Human-Intelligence.md)
- [SPEC-002 — Two-Ways Reference Comparison and Residual Localization](SPEC-002-Two-Ways-Reference-Comparison-and-Residual-Localization.md)
- [SPEC-003 — Reference Intervention and Qualification Protocol](SPEC-003-Reference-Intervention-and-Qualification-Protocol.md)
- [SPEC-004 — AI-Assisted Reference Growth Evaluation](SPEC-004-AI-Assisted-Reference-Growth-Evaluation.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Planned companion assets may not yet exist during repository assembly.

---

*Represent references so that they can be examined, inherited under qualified conditions, and grown without surrendering the subject's freedom to revise them.*
