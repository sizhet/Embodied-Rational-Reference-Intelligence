# ERRI Research and Intelligence Growth Map

**Embodied Rational Reference Intelligence (ERRI)**  
*Self-Generation, Growth, Intervention, and the Mission of Artificial Intelligence in Individual and Collective Intelligence Evolution*

Version: v0.1.0 \| December 24, 2026 \| Research navigation and proposed dependency map

**Human Author and Research Lead:** Sizhe Tan  
**AI Research Collaborator (acknowledged):** GPT-Obot (ChatGPT, OpenAI)

See [Authorship and AI research collaboration](README.md#16-authorship-citation-release-and-license) for roles, accountability, and scope of AI assistance.

## 1. Purpose and reading conventions

This map organizes ERRI as a growing research system rather than a collection of documents. It connects intellectual seeds, conceptual responsibilities, structural representations, candidate algorithms, examples, validation plans and opportunities for independent research. It is intended for readers who wish to understand not only what has been proposed but also what each proposal depends upon and what evidence could change it.

A dependency in this document is conceptual unless explicitly identified as an implementation prerequisite. A connection between research topics is not proof of empirical transfer. The release is a conceptual and engineering research proposal; its MVPs are planned, not completed.

For an accessible introduction, begin with [A Letter to the Reader](A-LETTER-TO-THE-READER.md), [Executive Summary](EXECUTIVE-SUMMARY.md) or [Quickstart](QUICKSTART.md).

## 2. The central research trajectory

<figure>
<img src="figures/Fig-001-ERRI-Overview.png" alt="ERRI overview" />
<figcaption aria-hidden="true">ERRI overview</figcaption>
</figure>

ERRI begins with three conditions: embodied existence, developmental boundedness and the inescapability of action. A subject must often act before acquiring all the knowledge or capabilities that would make its action well informed. The resulting developmental–action gap motivates the study of stage-appropriate rational references.

A rational reference is a provisional, purpose-sensitive support for recognition, evaluation, generation, action, verification and further evolution. Self-generation does not mean isolation from others; nor does it guarantee correctness. A subject may inherit references from its environment, compare them with experience, qualify them and develop its own methods of revision.

``` mermaid
flowchart TD
 A[Embodied existence and developmental limits] --> B[Unavoidable action]
 B --> C[Self-generated and inherited references]
 C --> D[Comparison and residual localization]
 D --> E[Qualification and authorized intervention]
 E --> F[Action and outcome verification]
 F --> G[Conditional inheritance and method growth]
 G --> C
 G --> H[Individual and collective co-growth]
 H --> I[Expanded developmental opportunities]
 I --> C
```

AI can potentially support every stage. Its productivity contribution and its contribution to retained reference intelligence must nevertheless be evaluated separately. Human re-enlightenment and evolutionary freedom are normative directions, not guaranteed consequences of this loop.

## 3. Core paper map

| Paper                                                                                        | Primary responsibility                                    | Main conceptual inputs     | Downstream use                    |
|----------------------------------------------------------------------------------------------|-----------------------------------------------------------|----------------------------|-----------------------------------|
| [ERRI-001](papers/ERRI-001-Embodied-Existence-and-the-Necessity-of-Rational-References.md)   | Foundations of embodied reference intelligence            | Embodied existence, action | All subsequent papers             |
| [ERRI-002](papers/ERRI-002-Developmentally-Bounded-Intelligence-and-Unavoidable-Action.md)   | Developmental–action gap                                  | 001                        | Stage-appropriate references, MTE |
| [ERRI-003](papers/ERRI-003-Self-Generation-of-Rational-Reference-Systems.md)                 | Reference generation and growth                           | 001–002, GRI               | SPEC-001, SPEC-002                |
| [ERRI-004](papers/ERRI-004-From-Physical-Motion-to-Human-and-Collective-Intelligence.md)     | Cross-domain structural analogy and its limits            | 001–003                    | EX-003, comparison research       |
| [ERRI-005](papers/ERRI-005-Growing-Individual-and-Collective-Rational-References.md)         | Individual and collective co-growth                       | 003–004                    | EX-004, MVP-05                    |
| [ERRI-006](papers/ERRI-006-Civilization-as-a-History-of-Reference-Growth-and-Inheritance.md) | Externalization and intergenerational inheritance         | 003, 005                   | 010–012                           |
| [ERRI-007](papers/ERRI-007-Reference-Intervention-Intelligence.md)                           | Intervention responsibilities and mechanisms              | 003, 005                   | SPEC-003                          |
| [ERRI-008](papers/ERRI-008-Beneficial-and-Harmful-Reference-Interventions.md)                | Intervention qualification and subject agency             | 007                        | EX-005, MVP-03                    |
| [ERRI-009](papers/ERRI-009-Two-Ways-Reference-Residuals-and-Autonomous-Reference-Growth.md)  | Bidirectional residual localization and autonomous growth | 003, 007–008               | SPEC-002, MVP-01/04/06            |
| [ERRI-010](papers/ERRI-010-The-Dual-Historical-Advantages-of-Artificial-Intelligence.md)     | Productivity and reference growth outcomes                | 005–009                    | SPEC-004, MVP-02                  |
| [ERRI-011](papers/ERRI-011-Artificial-Intelligence-and-Human-Re-Enlightenment.md)            | Developmental opportunity and re-enlightenment            | 006, 008, 010              | Evaluation and social research    |
| [ERRI-012](papers/ERRI-012-The-Mission-of-AI-and-the-Evolutionary-Freedom-of-Humanity.md)    | Subject preservation and evolutionary freedom             | 008, 010–011               | Research principles and relay     |

The numbering provides a reading sequence, not a compulsory execution order. Papers 007–009 can be studied independently after the foundational definitions; papers 010–012 can be read as a normative and empirical research agenda.

## 4. Six reference responsibilities and their interfaces

| Responsibility | Question                            | Candidate output                       | Qualification concern                  |
|----------------|-------------------------------------|----------------------------------------|----------------------------------------|
| Recognitive    | What is happening?                  | Observations and classifications       | Evidence and uncertainty               |
| Evaluative     | What matters here?                  | Criteria and priorities                | Purpose and value differences          |
| Generative     | What alternatives can be formed?    | Candidate references and actions       | Coverage and feasibility               |
| Action         | What can be done now?               | Scoped action plan                     | Authorization and consequences         |
| Verification   | What happened and why?              | Outcome evidence                       | Attribution and confounding            |
| Evolutionary   | What should be retained or revised? | Versioned reference and method changes | Transfer, regression and reversibility |

These are logical responsibilities, not six mandatory software modules or six physical trees. A reference asset represents a subject’s current support for a responsibility. A method asset describes how such support is generated, compared, qualified or revised. Both may evolve, but their validation histories must remain distinguishable.

## 5. Engineering specification map

| Specification                                                                         | Interface responsibility                                                                               | Principal consumers |
|---------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|---------------------|
| [SPEC-001](specs/SPEC-001-Embodied-Reference-System-Model.md)                         | Subject, context, reference nodes, evidence, residuals, methods, qualification and evolution records   | All MVPs            |
| [SPEC-002](specs/SPEC-002-Two-Ways-Reference-Comparison-and-Residual-Localization.md) | Perspective mapping, bidirectional comparison, typed residuals and conditional inheritance             | MVP-01, 04, 05, 06  |
| [SPEC-003](specs/SPEC-003-Reference-Intervention-and-Qualification-Protocol.md)       | Proposal, qualification, scoped authorization, execution and verification                              | MVP-03, 05, 06      |
| [SPEC-004](specs/SPEC-004-AI-Assisted-Reference-Growth-Evaluation.md)                 | Assisted performance, retained competence, transfer, developmental opportunity and collective outcomes | MVP-02, 05, 06      |

The minimum implementation can use structured text and manual comparison. Automated search, differential trees and learned methods are optional extensions whose benefits require comparative evidence. See [Implementation Guide](implementation/README.md).

## 6. Example-to-research map

| Example                                                                     | Accessible problem                                   | Research connection              |
|-----------------------------------------------------------------------------|------------------------------------------------------|----------------------------------|
| [EX-001](examples/EX-001-A-Child-Growing-a-Reference-System.md)             | A child learning through building and testing        | 002–003; retained understanding  |
| [EX-002](examples/EX-002-An-Individual-Who-Must-Make-a-Decision.md)         | A decision under a deadline                          | 001–003; consequential residuals |
| [EX-003](examples/EX-003-From-Navigation-to-Human-Life.md)                  | Navigation and human learning                        | 004; analogy boundaries          |
| [EX-004](examples/EX-004-A-Team-Growing-Its-Collective-Reference.md)        | A team coordinating different perspectives           | 005, 009; MVP-05                 |
| [EX-005](examples/EX-005-Recognizing-Misleading-Reference-Interventions.md) | Qualifying a persuasive external claim               | 007–008; MVP-03                  |
| [EX-006](examples/EX-006-From-AI-Answers-to-Growing-Human-Intelligence.md)  | Completing a task versus learning how to complete it | 010–012; MVP-02                  |

Examples are illustrative scenarios, not experimental evidence. They can become test fixtures after explicit operationalization, independent annotation and qualification.

## 7. Research governance and validation map

| Research asset                                                                                 | Responsibility                                                        |
|------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [Guiding Principles and High-Water Marks](research/GUIDING-PRINCIPLES-AND-HIGH-WATER-MARKS.md) | Preserve current research commitments and their revision conditions   |
| [Claims and Testable Hypotheses](research/CLAIMS-AND-TESTABLE-HYPOTHESES.md)                   | Distinguish propositions, hypotheses and normative commitments        |
| [Baselines and Related Thoughts](research/BASELINES-AND-RELATED-THOUGHTS.md)                   | Compare with relevant intellectual traditions and competitive methods |
| [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md)                                   | Define proposed experiments and acceptance conditions                 |
| [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md)                               | Expose limitations, unresolved questions and research entry points    |

A high-water mark is a versioned research reference, not an unquestionable conclusion. A counterexample may narrow its scope, require revision or justify retirement. Negative results should be retained alongside positive ones.

## 8. Six MVPs and their potential dependencies

| MVP / hypothesis | Proposed validation target                         | Competitive baseline                       | Reusable output                            |
|------------------|----------------------------------------------------|--------------------------------------------|--------------------------------------------|
| 01 / H-01        | Consequential residual localization                | Flat checklist or manual comparison        | Annotated residuals and comparison rules   |
| 02 / H-02        | Retained reference intelligence                    | Direct answers and strong tutoring         | Delayed retention and transfer protocol    |
| 03 / H-03        | Autonomous qualification of external references    | Fact-checking and source comparison        | Intervention qualification cases           |
| 04 / H-04        | Bidirectional comparison effectiveness and economy | Exhaustive or one-direction comparison     | Coverage, mapping error and cost benchmark |
| 05 / H-05        | Collective reference co-growth                     | Shared document and facilitated discussion | Shared and local reference records         |
| 06 / H-06        | Recursive intervention method learning             | Fixed intervention procedure               | Versioned methods and held-out evaluation  |

MVP-01 can provide fixtures for MVP-04; MVP-02 and MVP-03 can contribute evaluation and qualification procedures to MVP-05; all may provide failure cases for MVP-06. These are opportunities for conditional reuse, not hard scheduling dependencies. No MVP is required to wait for the completion of all others.

Functional acceptance establishes that a prototype performs its declared responsibility. Comparative validation asks whether it improves a specified outcome relative to a credible baseline, at an acceptable cost. Neither alone establishes broad social or historical claims.

## 9. Cross-repository intelligence inheritance

The following is a conceptual lineage map of selected SI research topics, not a verified inventory of released repositories or registered DOIs.

| Related topic                                            | Candidate inheritance into ERRI                                                                                    | Potential return contribution from ERRI                                     |
|----------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| GRI — Growing Reference Intelligence                     | Differential perspective selection, recursive reference/residual decomposition, growing reference and method trees | Embodied developmental–action gap and reference qualification               |
| EFI — Evolutionary Freedom of Intelligence               | Open-ended growth and intergenerational intelligence inheritance                                                   | Subject-centered evaluation of retained capability and future opportunities |
| NCII — Node CCC Intelligence Inheritance                 | Weak, partial and conditional inheritance; per-node growth                                                         | Reference-specific qualification and rollback cases                         |
| DSMEI — Dual-System Mountain-Echo Intelligence           | Bidirectional calling, perspective translation and caller-side mapping                                             | Human–AI and group reference comparison tasks                               |
| BUSI — Brain Unit Society Intelligence                   | Bottom-up autonomous interaction and growing cooperation                                                           | Collective reference formation without forced uniformity                    |
| RIMTE-SI — Rational Irrationality and MTE Selection      | Distinction between rational and selection spaces; threshold effects                                               | Qualification of accessible but misleading references                       |
| CORI — Collective Overreaction and Response Intelligence | Reference/observed response residuals and subject preservation                                                     | General intervention qualification and developmental outcomes               |
| MET — Method Evolution and Transfer                      | Decoupled method generation, execution and verification                                                            | Reference-generation and intervention-method learning tasks                 |

MTE means **Minimal Threshold Evolution**; MET means **Method Evolution and Transfer**. MTE addresses the role of thresholds in entry, selection and growth. MET addresses the evolution and transfer of methods. Their interaction is a research opportunity, not a reason to conflate them.

GRI is the immediate conceptual precursor. The other topics offer candidate structural or methodological inheritance. Any implementation claiming transfer should document the source version, retained responsibility, changed assumptions, evidence and failure conditions.

## 10. Figure navigation

| Figure                                                                            | Main reading anchor                   |
|-----------------------------------------------------------------------------------|---------------------------------------|
| [Fig-001](figures/Fig-001-ERRI-Overview.png)                                      | Overall research architecture         |
| [Fig-002](figures/Fig-002-Embodied-Existence-and-Unavoidable-Action.png)          | 001–002: developmental–action gap     |
| [Fig-003](figures/Fig-003-Self-Generation-and-Growth-of-Rational-References.png)  | 003: reference growth                 |
| [Fig-004](figures/Fig-004-From-Physical-Motion-to-Human-Intelligence.png)         | 004: cross-domain analogy             |
| [Fig-005](figures/Fig-005-Individual-and-Collective-Reference-Co-Growth.png)      | 005: co-growth                        |
| [Fig-006](figures/Fig-006-Civilization-as-Reference-Intelligence-Evolution.png)   | 006: civilization and inheritance     |
| [Fig-007](figures/Fig-007-Beneficial-and-Harmful-Reference-Interventions.png)     | 007–008: intervention qualification   |
| [Fig-008](figures/Fig-008-Two-Ways-Reference-Residuals-and-Autonomous-Growth.png) | 009: bidirectional residuals          |
| [Fig-009](figures/Fig-009-Dual-Historical-Advantages-of-AI.png)                   | 010: dual historical opportunities    |
| [Fig-010](figures/Fig-010-AI-Re-Enlightenment-and-Evolutionary-Freedom.png)       | 011–012: re-enlightenment and freedom |

Figures are conceptual illustrations. Where a visual simplification conflicts with a specification, the qualified textual definition takes precedence. See [Figure Index](FIGURE-INDEX.md).

## 11. Intellectual lineage and open growth

[DISC-001](discussions/DISC-001-From-GRI-to-Embodied-Rational-Reference-Intelligence.md) records the conceptual transition from GRI on December 23 to ERRI on December 24, 2026. [DISC-002](discussions/DISC-002-Why-This-Research-Should-Be-Shared.md) records the motivation for sharing this research and lowering the threshold for further contribution.

Future growth may occur along six directions: foundational definitions; structural and algorithmic comparison; intervention qualification; individual and collective learning; recursive method evolution; and the social conditions of AI-assisted developmental opportunity. The open residual register organizes these directions as OR-01–04, OR-05–10, OR-11–14, OR-15–18, OR-19–21 and OR-22–26 respectively.

A contribution need not accept the entire ERRI framework. An observation, counterexample, reproducible fixture, controlled experiment, qualified method or independent theoretical extension can all be useful. See [Relay Guide](relay/README.md).

## 12. Maintaining the map as a growing research asset

A proposed dependency record should identify its source and target, relationship type, responsibility transferred, scope, evidence status, and revision conditions. For example:

``` yaml
id: DEP-EXAMPLE-001
source: SPEC-002
target: MVP-04
relationship: proposed_implementation_dependency
responsibility: bidirectional_reference_comparison
scope: typed_reference_fixtures
status: proposed
evidence: []
revision_trigger: mapping_errors_or_unacceptable_comparison_cost
```

Useful relationship types include conceptual precursor, structural inheritance, implementation dependency, validation target, evidence support, contradiction and potential mutual reinforcement. Evidence support must not be inferred from conceptual similarity. Cycles are permissible for feedback and co-growth, but should not conceal circular justification.

Before release, check all relative paths, terminology, figure labels and citation metadata. Future revisions should preserve superseded records where practical, distinguish changed hypotheses from changed evidence, and document why a dependency was added or removed.

## 13. Root navigation and release boundary

Start with [README](README.md), [Abstract](ABSTRACT.md), [Executive Summary](EXECUTIVE-SUMMARY.md), [Letter](A-LETTER-TO-THE-READER.md) or [Quickstart](QUICKSTART.md). [Glossary](GLOSSARY.md), [Figure Index](FIGURE-INDEX.md) and [Relay Invitation](RELAY-INVITATION.md) provide additional navigation. Release metadata, citation and the ResearchGate overview are separate publication assets. This map does not assert that a DOI has been registered or that all planned assets have been independently checked.

## 14. Closing perspective

A research map should help people locate what is known, what is assumed, what can be tested and what remains open. Its value is not merely the organization of existing intelligence, but the opportunities it creates for new intelligence to grow.

*Preserve the lineage of what has grown, expose the boundaries of what has been qualified, and leave the next contributor a place from which to begin.*

Christmas Eve, December 24, 2026.
