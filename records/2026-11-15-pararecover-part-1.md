# ParaRecover — original submitted notes, Part 1

Received: 15 November 2026. Original wording preserved below.

---

LLM tasks increasingly involve multi-turn parallel processes; as such, evaluating agents' planning, decision-making, and error-recovery in multi-turn parallel processes is an important task. Existing agent evals typically focus on final task outcomes, but this measure is limited in implying reliable agent behavior. An agent may still complete a task through redundant calls or incorrect recovery strategies, which can drive costs in real-world systems.
ParaRecover is a benchmark designed for complex multi-turn parallel processes. ParaRecover covers two difficulty levels: LEVEL-1 only includes errors in the most recent execution, LEVEL-2 involves multi-turn propagation and various error types and comprehensively evaluates the agent's error localization and replanning capabilities. To further define the evaluation, the authors also introduce the SDE  rubric (Structural Integrity, Diagnostic Reasoning, and Evolutionary Reasoning).

This is part 1 of the notes
