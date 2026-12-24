# EX-006 --- From AI Answers to Growing Human Intelligence

**Project:** Embodied Rational Reference Intelligence (ERRI)\
**Version:** v0.1.0\
**Status:** Illustrative example and proposed validation exercise\
**Date:** December 24, 2026

> An answer can solve a problem today. A growing intelligence can help its subject solve many unfamiliar problems tomorrow.

## 1. Why This Example Matters

Imagine two people who have access to the same capable AI assistant. Both complete a difficult task successfully. Both receive useful answers. Yet one may finish the task with little change in personal understanding, while the other may acquire a reusable way of thinking.

The difference is not necessarily in the intelligence of the AI. It may lie in how the interaction is organized, what the subject needs, and which outcomes are evaluated.

This example explores three complementary forms of assistance: producing an answer, growing the reference system through which a person understands a problem, and growing the methods through which that person can generate and improve future reference systems.

The story is fictional. Its numbers are illustrative, not experimental results. No claim is made that one interaction style is universally superior.

## 2. A Familiar Story: Two Learners and One Spreadsheet

Alex and Robin work at a small community center. Neither has much experience with spreadsheets. Their manager asks them to prepare a monthly summary of workshop attendance. The report is due tomorrow.

The spreadsheet contains one row per registration, with a workshop name, participant identifier, registration date, and attendance status. Some participants have registered for multiple workshops. Some registrations were cancelled.

The manager asks a seemingly simple question: How many people attended each workshop, and how many different people did the center serve?

Both learners know how to enter data and perform basic arithmetic. Neither initially recognizes the distinction between counting attendance records and counting distinct people. Their intelligence is sufficient to begin the work but not yet sufficient to confidently complete it. Waiting until they become spreadsheet experts is not a realistic option.

This is a small instance of the developmental-action gap discussed in [ERRI-002](../papers/ERRI-002-Developmentally-Bounded-Intelligence-and-Unavoidable-Action.md).

## 3. Path A: Receiving a Useful Answer

Alex asks an AI assistant to produce the report. The assistant asks for the column definitions and clarifies that cancelled registrations should not count. It provides formulas and instructions for a summary table, including a distinct count of participant identifiers.

Alex follows the instructions, checks the results against a small sample, and completes the report. The manager receives a useful deliverable on time.

This is a legitimate achievement. Direct assistance saves time, reduces repetitive work, and may enable a person to perform a task beyond their current independent capability. There is no reason to insist that every routine task become a lesson.

But Alex has not yet developed a reliable explanation of why the two counts differ. If the next report uses a different table layout, Alex may need fresh assistance. That is a possibility, not a demonstrated outcome: Alex may also learn from reading and using the answer.

## 4. Path B: Receiving an Answer and Growing a Reference

Robin begins with the same request but adds: "Help me understand how to recognize this kind of problem next time."

The assistant provides a small example before introducing formulas. It uses invented identifiers rather than real participant data.

  Participant   Workshop   Status
  ------------- ---------- -----------
  P01           Drawing    Attended
  P02           Drawing    Attended
  P01           Music      Attended
  P03           Music      Cancelled
  P04           Music      Attended

Robin initially counts four attended rows and concludes that four people were served. The assistant asks whether P01 is one person or two. Robin notices the distinction and corrects the answer.

There are four attendance occurrences, three distinct people, two drawing attendees, and two music attendees. The sum of the workshop counts is four, while the distinct count across workshops is three.

The assistant then asks Robin to predict what would happen if a duplicate copy of the first row were accidentally inserted. Robin realizes that counting records can be sensitive to duplicate data. A distinct participant count may remain unchanged, but that alone cannot establish that the dataset is correct.

Robin now has a reference for distinguishing an event, an entity, and a record representing either. The formula is still useful, but it is no longer the only intelligence acquired.

## 5. From a Reference to a Reference-Generation Method

The next week, Robin receives a different assignment: summarize equipment loans. A person may borrow several items, and an item may be borrowed repeatedly.

Rather than immediately searching for a formula, Robin asks:

-   What is the entity being counted?
-   What event does each row represent?
-   What is the relevant time interval?
-   Which records qualify for inclusion?
-   What identifies a distinct entity or event?
-   How can the result be checked against a small example?

These questions form a candidate method for generating a reference system for a new counting problem. The method is not limited to the original attendance report.

Robin may still use AI to produce the implementation. Independent intelligence does not require refusing useful tools. The important difference is that Robin can now specify the task more precisely, detect some errors, and explain why a proposed calculation is appropriate.

This is a potential instance of Method Evolution and Transfer (MET): a method developed in one context is conditionally inherited, adapted, and tested in another.

## 6. Six Reference Responsibilities in Everyday Learning

The ERRI framework distinguishes six functional responsibilities. In this story they become ordinary questions rather than abstract terminology.

  ----------------------------------------------------------------------------------------------
  Reference responsibility            Learner's question
  ----------------------------------- ----------------------------------------------------------
  Recognitive                         What does a row actually represent?

  Evaluative                          What would count as a correct report?

  Generative                          What alternative calculations could answer the question?

  Action                              How can I implement the chosen calculation?

  Verification                        How can I check the result independently?

  Evolutionary                        What should I retain or revise for the next problem?
  ----------------------------------------------------------------------------------------------

A learner need not explicitly construct all six components on every occasion. They are a way of locating missing intelligence and deciding which kind of assistance would be useful.

For example, supplying another formula may not resolve a misunderstanding about the entity being counted. Conversely, a learner who understands the distinction may need only a syntax reminder.

## 7. Three Levels of Intelligent Assistance

  ------------------------------------------------------------------------------------------------------------------------------------------------------
  Level                                    Immediate contribution                      Potential retained contribution
  ---------------------------------------- ------------------------------------------- -----------------------------------------------------------------
  Answer assistance                        A usable report or formula                  Familiarity with a particular solution

  Reference assistance                     A clarified model of the problem            Understanding of entities, events, and qualification conditions

  Reference-generation-method assistance   A reusable way to frame and test problems   Improved capacity to generate and revise future references
  ------------------------------------------------------------------------------------------------------------------------------------------------------

These are functional distinctions, not a rigid ranking. A person facing an urgent deadline may appropriately prioritize the first level. A learner preparing for recurring responsibilities may benefit from the second and third levels.

A single interaction can serve all three. The assistant can provide a usable answer first, explain the crucial distinction briefly, and offer a small optional exercise afterward.

## 8. Two-Ways Reference Comparison

The learner is not an empty container and the assistant is not an unquestionable authority.

Suppose the AI initially assumes that every row marked "Attended" represents a unique attendance event. Robin explains that staff sometimes enter a second record when correcting a spelling mistake. This local operational knowledge is absent from the assistant's initial reference.

The comparison now has two directions. Robin can inherit the assistant's distinction between record counts and distinct entities. The assistant can incorporate Robin's knowledge about the registration process into its working context.

In SI terms, Two-Ways CCC can be used to identify shared structure and directional residuals under an explicit mapping. In this example, the mapping concerns the meanings of participant identifiers, status fields, and registration records. A residual may represent missing knowledge, conflicting assumptions, or an unresolved ambiguity.

The correction improves the current joint task. It does not establish that the AI model has permanently learned the correction. Persistent method storage, contextual adaptation, and model-parameter learning are distinct mechanisms.

The full proposed comparison structure is discussed in [ERRI-009](../papers/ERRI-009-Two-Ways-Reference-Residuals-and-Autonomous-Reference-Growth.md).

## 9. Growing at a Reachable Threshold

Robin does not need to study database theory before preparing a useful report. A five-row example provides a relatively inexpensive entry point into an important distinction.

Minimal Threshold Evolution (MTE) offers a research perspective on such local transitions. A small, reachable improvement can make further improvements accessible: understanding a distinct count may lead to recognizing duplicate records, which may lead to understanding data provenance and validation.

Lowering the entry threshold is not the same as lowering the standard of correctness. The example must still be checked, the assumptions made explicit, and the resulting method tested on new cases.

The appropriate next step depends on the learner's current reference, available time, and purpose. An explanation that is helpful to one person may be unnecessary or overwhelming to another.

## 10. Two Outcomes, Not One

A successful AI-assisted report demonstrates a task outcome. It does not, by itself, demonstrate a retained learning outcome.

  ----------------------------------------------------------------------------------------------------------------------------
  Evaluation question                                   Task outcome                      Retained intelligence outcome
  ----------------------------------------------------- --------------------------------- ------------------------------------
  Was the report correct?                               Directly relevant                 Insufficient alone

  How much time was required?                           Directly relevant                 Helps assess learning cost

  Can the learner explain the counting unit?            Useful for verification           Directly relevant

  Can the learner detect a new ambiguity?               Useful in later work              Evidence of transfer

  Can the learner solve a comparable task without AI?   Not required for every workflow   Evidence of independent capability

  Can the learner decide when AI is needed?             Supports effective tool use       Evidence of metacognitive growth
  ----------------------------------------------------------------------------------------------------------------------------

Independent performance is a useful measurement condition, not a moral requirement that people work without tools. Accessibility needs and ordinary tool use should be respected. A learner may become more autonomous precisely by learning how to use assistance effectively and verify its results.

The dual-outcome framework connects this example to [ERRI-010](../papers/ERRI-010-The-Dual-Historical-Advantages-of-Artificial-Intelligence.md).

## 11. A Small Exercise for the Reader

Consider a library dataset with the following rows:

  Borrower   Book copy   Loan event   Status
  ---------- ----------- ------------ -----------
  B01        C10         L01          Returned
  B01        C11         L02          Active
  B02        C10         L03          Active
  B03        C12         L04          Cancelled
  B02        C10         L03          Active

Before asking an AI for a formula, identify the counting unit for each question: How many distinct borrowers have active loans? How many distinct active loan events exist? How many copies are currently on loan? What data-quality issue is visible?

A reasonable answer under the stated assumptions is two borrowers, two distinct active loan events, and two distinct copies. The last row repeats L03 and should be investigated before being treated as another event. The status and timing assumptions should also be checked against the library's actual rules.

Now change the question: How many distinct borrowers completed a loan? The relevant status and counting unit change. Under this toy dataset, the answer is one. The earlier formula may need modification, but the framing method remains useful.

## 12. A Lightweight Validation Proposal

A small study could compare three assistance conditions using synthetic datasets and consenting adult participants with comparable spreadsheet experience.

-   **Answer-first:** a correct solution, implementation instructions, and ordinary verification guidance.
-   **Reference-growth:** the same solution plus a worked conceptual example and prediction exercise.
-   **Method-growth:** the reference-growth condition plus a reusable framing method and practice on a structurally different problem.

Use a pretest, an assisted task, an immediate unaided transfer task, and a delayed transfer task approximately one week later. Randomize participants where feasible, keep AI access and model configuration consistent, and record actual time and interaction cost. Use equivalent but nonidentical test problems, blinded scoring where practical, and a prespecified rubric. Permit appropriate accessibility accommodations consistently across conditions.

Measure report correctness, completion time, explanation quality, ambiguity detection, independent transfer, confidence calibration, and appropriate requests for help. Record both benefits and burdens. A time-matched comparison can help distinguish the effect of interaction design from additional practice time.

Three candidate hypotheses are:

1.  Reference-growth assistance improves conceptual explanation and transfer relative to answer-first assistance under comparable conditions.
2.  Method-growth assistance improves recognition of counting-unit and qualification ambiguities in unfamiliar tasks.
3.  Adaptive assistance that respects the learner's available time can preserve useful task performance while supporting retained intelligence growth.

These hypotheses may fail. Additional explanation may increase cognitive load, reduce immediate productivity, or produce no durable transfer. A direct answer may itself support substantial learning. The study should report null and negative outcomes and uncertainty rather than presume a preferred result.

No real participant records are necessary for this exercise. Any later human study should use informed consent, appropriate privacy protections, and applicable ethical review.

## 13. From Individual Learning to Collective Growth

Suppose Alex and Robin share their experiences with colleagues. Alex contributes an efficient implementation; Robin contributes the framing questions; another colleague identifies an exception in the registration process.

The team can retain a qualified shared method without requiring everyone to use identical tools or possess identical expertise. Local differences and unresolved questions remain available for future investigation.

This extends the story toward the collective reference growth illustrated in [EX-004](EX-004-A-Team-Growing-Its-Collective-Reference.md). It also illustrates why the productivity and reference intelligence revolutions may reinforce each other: productive work generates evidence and experience, while improved references and methods may make subsequent work more effective.

Such reinforcement is conditional. It requires opportunities to reflect, share, verify, and retain what has been learned. It is not an automatic consequence of deploying AI.

## 14. Research Relay

This example invites educators, AI product designers, managers, and learners to explore a practical question: when should assistance provide an answer, when should it help grow a reference, and when should it help grow a reference-generation method?

Possible extensions include adaptive tutoring, user-controlled assistance modes, lightweight method notebooks, delayed transfer evaluation, and team-level method inheritance. A useful design should preserve the option to request direct help, question the assistant, consult alternative sources, and decline unnecessary instruction.

Related planned assets:

-   [ERRI-011 --- Artificial Intelligence and Human Re-Enlightenment](../papers/ERRI-011-Artificial-Intelligence-and-Human-Re-Enlightenment.md)
-   [ERRI-012 --- The Mission of AI and the Evolutionary Freedom of Humanity](../papers/ERRI-012-The-Mission-of-AI-and-the-Evolutionary-Freedom-of-Humanity.md)
-   [SPEC-004 --- AI-Assisted Reference Growth Evaluation](../specs/SPEC-004-AI-Assisted-Reference-Growth-Evaluation.md)
-   [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
-   [Fig-009 --- Dual Historical Advantages of AI](../figures/Fig-009-Dual-Historical-Advantages-of-AI.png)
-   [Fig-010 --- AI Re-Enlightenment and Evolutionary Freedom](../figures/Fig-010-AI-Re-Enlightenment-and-Evolutionary-Freedom.png)

The specifications, research roadmap, and figures are planned repository assets; their links become active when those assets are added.

## 15. Closing Reflection

A person who receives a useful answer has received something valuable. A person who also acquires a better way of understanding, questioning, and generating future answers may have received a different and enduring form of value.

The purpose of growth-oriented assistance is not to turn every human being into an unaided expert. It is to make the opportunity for intellectual development more accessible, while respecting the subject's needs, choices, and circumstances.

Let AI help people accomplish what they need to accomplish today. Let it also, whenever appropriate, help them grow the intelligence with which they can understand and shape tomorrow.

------------------------------------------------------------------------

*An open research relay, dedicated to the pioneers who have helped others acquire the freedom and capability to learn, create, and grow.*
