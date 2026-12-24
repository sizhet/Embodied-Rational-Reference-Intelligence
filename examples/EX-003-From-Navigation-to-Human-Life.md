# EX-003 --- From Navigation to Human Life

*Two parallel stories of reference growth, direction correction, and evolutionary freedom*

**Project:** Embodied Rational Reference Intelligence (ERRI)\
**Version:** v0.1.0 · December 24, 2026\
**Status:** Illustrative example and open research proposal; not an empirical case study.

## 1. Two journeys

Imagine a small delivery robot crossing a university campus. It has a destination, a map, a battery, and sensors. Its map is useful but incomplete. A familiar passage has been closed for maintenance.

Now imagine Daniel, an adult who has decided to learn a new professional skill while continuing to work and care for his family. He has a goal, a schedule, some previous experience, and advice from several people. His understanding of the journey is also incomplete.

Both travelers must act with imperfect intelligence. Both need references against which to interpret their present situation and evaluate possible next steps. Both may discover that their original references need improvement.

But Daniel can ask a question that the delivery robot, as configured in this story, is not authorized to answer for itself: Is the destination still worth pursuing?

These fictional journeys illustrate a structural analogy, not an equivalence between human life and machine navigation.

## 2. Story A --- A robot encounters a changing world

The robot estimates its position using wheel motion and inertial measurements, supported by occasional observations of known landmarks. Its route planner uses a map and a destination. Its controller attempts to follow the selected route while respecting safety constraints.

These are different responsibilities. A coordinate frame expresses position; a state estimate describes where the robot may be; a map represents aspects of the environment; a route specifies intended motion; and a controller generates actions. Together they support navigation, but they are not interchangeable.

After traveling along a wet path, the robot discovers that its estimated position is inconsistent with a recognized landmark. Wheel slip is one possible explanation. Sensor error or incorrect landmark identification are others.

The robot slows down and checks the observation rather than immediately assuming that either its estimate or the landmark is correct. Once the observation is qualified, it updates its state estimate with appropriate uncertainty.

A little farther along, it encounters the closed passage. Its position may now be correctly estimated, yet its planned route is no longer feasible. It must solve a different problem: finding another safe route.

If a qualified observation confirms that the closure is persistent, a map-maintenance process may record the affected passage and the conditions under which the information applies. A temporary closure should not automatically become a permanent map change.

The robot has encountered three distinct residuals:

-   A discrepancy between estimated position and observed evidence.
-   A discrepancy between planned movement and feasible movement.
-   A discrepancy between the map's representation and the current environment.

Correcting one does not necessarily correct the others.

## 3. From correction to growing navigation intelligence

Consider four possible responses to repeated navigation failures:

  -----------------------------------------------------------------------------------------------------------------------
  Response                What changes?                               Potential benefit
  ----------------------- ------------------------------------------- ---------------------------------------------------
  Steering correction     Current action                              Return toward the intended path

  State recalibration     Position estimate and uncertainty           Improve subsequent localization

  Map or route revision   Environmental or action reference           Avoid an unsuitable passage

  Method improvement      Localization, mapping, or planning method   Improve responses to future unfamiliar situations
  -----------------------------------------------------------------------------------------------------------------------

The first three may be supported by ordinary feedback, estimation, and planning systems. The fourth requires a mechanism for proposing, testing, selecting, and retaining improved methods. None of these capabilities should be presumed merely because a robot uses AI.

Suppose an engineering team discovers that wheel-based estimates become unreliable under certain surface conditions. It tests a candidate method that gives more weight to independently qualified observations when those conditions are detected. The candidate is retained only if it improves performance on appropriate tests without compromising safety elsewhere.

The resulting intelligence is not simply a corrected position. It is a conditional method for obtaining better position estimates in a class of situations.

This is a small illustration of Method Evolution and Transfer (MET). The local nature of the change also motivates a Minimal Threshold Evolution (MTE) question: can a useful improvement be obtained through a sufficiently small, feasible, and qualified change rather than rebuilding the whole system?

## 4. Story B --- Daniel's learning journey

Daniel wants to become capable of analyzing data at work. He initially assumes that completing an online course will be sufficient. He schedules one hour of study every evening and plans to finish in three months.

After several weeks, he has watched many lessons but struggles to solve an unfamiliar problem without following an example. His evening schedule also proves difficult to sustain.

His initial reference system contains a useful goal, a learning method, a schedule, and a measure of progress. It is not useless. But some of its assumptions need examination.

Daniel asks an AI assistant for help. Instead of treating course completion as the only measure of progress, they compare it with his ability to explain a concept, solve a new problem, and recognize when a method is inappropriate.

Daniel contributes information the assistant does not possess: the actual demands of his job, his family responsibilities, his fatigue, and the kinds of problems he wants to solve. The assistant proposes candidate learning exercises and alternative schedules. Daniel evaluates them against his circumstances.

Together they identify several residuals:

-   Course completion is not equivalent to independent competence.
-   The planned schedule does not fit Daniel's available energy and time.
-   Some course topics have little relevance to his immediate work needs.
-   Daniel does not yet know which learning methods transfer best to unfamiliar tasks.

Rather than abandoning the whole plan, he tries three shorter practice sessions each week, including one unfamiliar problem without AI assistance. He keeps a small record of what he can explain, what he can perform independently, and where he still needs help.

After a few weeks, he reviews the results. If the new method is useful, he retains it conditionally. If not, he revises it. The story does not assume that the first alternative succeeds.

## 5. The destination itself can change

Daniel eventually realizes that his original goal was partly inherited from a colleague's advice. He enjoys interpreting operational problems more than building elaborate predictive models. He may decide to focus on practical analysis and communication instead.

This is not necessarily a failure to follow the original route. It may be a qualified revision of the destination itself.

However, a changed goal is not automatically an improved goal. Daniel should consider evidence, commitments, opportunity costs, other people's legitimate interests, and his own values. He may also conclude that the original goal remains appropriate.

A human reference system includes purposes and values as well as empirical beliefs and methods. These cannot all be evaluated by the same numerical error measure.

A robot may also be designed to revise subgoals or select among destinations under authorized constraints. The distinction here is not that machines can never revise goals. It is that human purposes involve lived experience, responsibility, value judgments, and legitimate agency that cannot be reduced to a route-planning objective.

## 6. Six reference responsibilities in parallel

  ----------------------------------------------------------------------------------------------------------------------
  Responsibility          Navigation example                               Human learning example
  ----------------------- ------------------------------------------------ ---------------------------------------------
  Recognitive             Estimate location and detect obstacles           Understand present skills and circumstances

  Evaluative              Assess route feasibility and safety              Judge relevance, cost, and progress

  Generative              Propose alternative routes                       Generate learning plans and possible goals

  Action                  Select and execute a safe movement               Undertake a practice session or seek help

  Verification            Compare observations with predicted motion       Test understanding and independent transfer

  Evolutionary            Qualify and retain improved navigation methods   Revise references and learning methods
  ----------------------------------------------------------------------------------------------------------------------

These are functional responsibilities, not six mandatory software modules. A reference asset may support several responsibilities, and a responsibility may require several assets.

See [ERRI-003](../papers/ERRI-003-Self-Generation-of-Rational-Reference-Systems.md) for the broader reference-generation framework and [ERRI-004](../papers/ERRI-004-From-Physical-Motion-to-Human-and-Collective-Intelligence.md) for the cross-domain argument.

## 7. Two-Ways CCC: learning from both sides

A comparison should not begin by assuming that one reference is entirely correct and the other entirely defective.

In navigation, the map may contain useful geometry that current observations cannot recover, while observations may reveal changes absent from the map. Neither source is universally authoritative. Their reliability depends on conditions, provenance, and uncertainty.

In Daniel's case, the AI may possess useful general methods, while Daniel possesses situated knowledge of his goals and circumstances. A candidate common structure is their agreement that independent problem solving matters. Daniel-side residuals may include missing technical methods; assistant-side residuals may include missing contextual constraints. A jointly open question is which practice schedule actually works for Daniel.

Two-Ways CCC provides a proposed SI comparison perspective: identify qualified common structures and examine the residuals in both directions. Before comparison, align the meaning, scope, and purpose of the references. Preserve unresolved translation uncertainty rather than treating it as a proven contradiction.

A residual is a candidate for investigation, not an instruction to erase a difference. Some differences require evidence; others require conditional branches, negotiation, or preservation.

The assistant's improved understanding within a conversation is also not evidence that its underlying model parameters have learned. Persistent method updates require an explicit, authorized retention and validation mechanism.

## 8. Local growth rather than complete reconstruction

Daniel does not need to redesign his entire life to improve one learning method. The navigation team does not necessarily need to replace the entire localization system to handle one class of surface conditions.

A differential-tree representation could organize candidate changes by responsibility and scope:

``` text
Reference system
├── Recognition
│   └── Current-state estimation
├── Evaluation
│   └── Progress or feasibility criteria
├── Generation and action
│   └── Candidate route or learning schedule
├── Verification
│   └── Independent observation or transfer test
└── Evolution
    └── Conditional method inheritance
```

This is an illustrative organization, not a canonical SI schema. Dependencies between branches must be tracked: a changed goal may invalidate several downstream criteria, whereas a local schedule change may leave the goal intact.

MTE (Minimal Threshold Evolution) motivates investigating accessible, bounded changes that can be tested and retained. It does not guarantee that the smallest change is best, or that low-cost changes are safe. MET (Method Evolution and Transfer) addresses the growth and conditional reuse of the methods themselves.

## 9. Three kinds of residual

  -----------------------------------------------------------------------------------------------------------------------------------------------
  Residual                   Question                                                    Appropriate response
  -------------------------- ----------------------------------------------------------- --------------------------------------------------------
  Empirical                  Is the representation consistent with qualified evidence?   Observe, compare, recalibrate

  Practical                  Does the action achieve its intended result?                Test, revise the plan or method

  Normative or perspective   Are the purposes, values, or viewpoints different?          Clarify, deliberate, negotiate, or preserve difference
  -----------------------------------------------------------------------------------------------------------------------------------------------

The third category is particularly important in human life. A disagreement about what constitutes a worthwhile career cannot be settled merely by improving a position estimate or optimizing a single score.

Some empirical claims within such disagreements can be tested. Value conflicts may remain even after factual uncertainties have been reduced.

## 10. Helping the traveler and growing the traveler

An intelligent helper can provide a route, explain why the route is suitable, or help a traveler develop better methods for finding and evaluating routes.

All three forms of assistance can be valuable. A person facing an urgent problem may reasonably prefer direct assistance. A learner with time and interest may benefit from explanation and independent practice. An accessibility tool may remain essential even when the user's intelligence grows.

The important distinction is between assisted performance and retained capability. Daniel may complete a difficult analysis with AI support without yet being able to perform it independently. Both achievements deserve recognition, but they should be evaluated separately.

An AI assistant should not silently substitute its own preferred life destination for Daniel's. It can help clarify tradeoffs, reveal overlooked options, identify uncertainty, and support verification. Daniel retains responsibility for his choices, subject to the rights and legitimate interests of others.

## 11. A small research relay

A lightweight comparative experiment could use two safe, simulated tasks: a navigation exercise with changing obstacles and a learning exercise with unfamiliar problems.

Compare three assistance conditions: direct solutions, reference explanations, and reference explanations combined with guided method revision. Give participants comparable time and information, and record both immediate task success and performance on a later unfamiliar task without the experimental assistance.

Measure route or task success, errors, time, calibration of confidence, explanation quality, and transfer. For the human task, also ask participants whether they understood the alternatives and retained meaningful choice. Keep ordinary accessibility accommodations available and distinguish them from experimental assistance.

For navigation, evaluate candidate methods on held-out simulated conditions and enforce safety constraints. For human learning, obtain consent, avoid consequential life decisions, and protect participant data. Do not interpret a small pilot as proof of a general theory of human development.

**Testable hypothesis:** reference-oriented and method-oriented assistance may improve later transfer relative to direct solutions under suitable conditions. Direct solutions may instead be more efficient for immediate tasks. The relative effects, costs, and boundary conditions remain open.

## 12. Open questions for the reader

-   Which references in your own daily life are inherited, and which have you generated or revised yourself?
-   When a plan fails, how do you distinguish an execution error from an inadequate reference or an unsuitable goal?
-   What kinds of assistance help you solve today's problem but leave tomorrow's capability unchanged?
-   How can a group coordinate its journey without requiring every member to adopt the same personal destination?

These questions connect the example to collective reference growth, reference intervention, and evolutionary freedom.

## 13. Closing reflection

Navigation intelligence helps a traveler discover where they are, where they might go, and how they might get there. Growing reference intelligence adds the possibility of improving the references and methods through which those questions are answered.

Human life adds a further responsibility: the freedom to reconsider what makes a destination worth pursuing.

*An intelligent helper can help us find a path. A growth-oriented intelligent helper can also help us develop the capacity to examine our paths, revise our references, and choose our destinations with greater understanding.*

## Related research assets

-   [ERRI-005 --- Growing Individual and Collective Rational References](../papers/ERRI-005-Growing-Individual-and-Collective-Rational-References.md)
-   [ERRI-009 --- Two-Ways Reference Residuals and Autonomous Reference Growth](../papers/ERRI-009-Two-Ways-Reference-Residuals-and-Autonomous-Reference-Growth.md)
-   [ERRI-012 --- The Mission of AI and the Evolutionary Freedom of Humanity](../papers/ERRI-012-The-Mission-of-AI-and-the-Evolutionary-Freedom-of-Humanity.md)
-   [Fig-004 --- From Physical Motion to Human Intelligence](../figures/Fig-004-From-Physical-Motion-to-Human-Intelligence.png) (planned)
-   [SPEC-002 --- Two-Ways Reference Comparison and Residual Localization](../specs/SPEC-002-Two-Ways-Reference-Comparison-and-Residual-Localization.md) (planned)
-   [EX-004 --- A Team Growing Its Collective Reference](EX-004-A-Team-Growing-Its-Collective-Reference.md) (planned)

------------------------------------------------------------------------

*ERRI · Open research relay · Christmas Eve, 2026*
