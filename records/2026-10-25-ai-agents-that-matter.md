# Original submitted reading notes — 25 October 2026

Record note: Submitted wording is preserved; chat HTML spacing entities and redundant blank lines are normalized. The attached image contains Table 1 of the paper; it is transcribed in the formatted entry. This records the expanded submission, not the earlier partial paste.

---

AI agents that matter paper notes

Apparent thesis (from abstract): There are (as of 2024) several shortcoming in evaluating and benchmarking agents that hinders their usefulness in real-world applications.

1. Narrow focus on accuracy without attention to other metrics. As a result, state of the art agents are needlessly complex and costly. Rather, the focus should be to jointly optimize accuracy and cost.
2. The benchmarking needs of model developers (people who build the LLM) and downstream developers (people who build *off* the LLM) have been conflated, making it hard to separate which agents are good at what
3. Many agent benchmarks have inadequate holdout sets, even sometimes none. As a result, agents become fragile and overly fit to benchmarks.

(A holdout set is a collection of test cases kept separate from the cases used to train or improve a system. It tests whether the system can handle cases it wasn't specifically developed around. Consider the example of building a maths tutor. You use 80 problems to develop it, check its mistakes, and improve its instructions. You then keep another 20 problems aside to evaluate it on afterwards - these 20 are the holdout set)

4. There is (as of 2024) insufficient standardization in evaluation practices that leads to lack of reproducibility.

\*How does agent benchmarking differ from LLM benchmarking?\*

Agents can be used for tasks that are harder and that often don't have a single correct answer. They also can cost much more. As such, agent benchmarking comes with distinct challenges.

1. Agent evaluations should be cost-controlled.

The models underlying most AI agents are probabilistic. Thus, calling the underlying model multiple times can increase accuracy while inflating cost. Agent evaluations ought to be cost controlled so as to not encourage researchers to develop costly agents that exploit this fact and "top" the leaderboard.

2. Jointly optimizing for accuracy and cost yields better agent design.
3. Model developers and downstream developers have different needs
4. Without proper holdouts, agent benchmarking enables shortcuts
5. Agent evals lack standardization and reproducibility.

Note: Im now realizing this intro is mostly a restatement of the abstract so just keep whatever adds only dont repeat for repetitions sake please

Even if not caring about cost and only caring about innovative agent design, agent evaluations must still control for cost. Accuracy alone cannot identify progress because it can be improved by meaningless methods such as retrying.

To show this they bascially take complex agents and compare it on cost vs accuracy vs simple baselines like a baseline model on temp 0, then trying warming that model to temp 0.5, and then a third escalating from cheap models to more expensive ones if a task fails. They showed the complex agents barely outperformed the simple baselines on a combination of accuracy and task.

There are four different generality levels for agent evals:

1. Distribution -specific benchmarks are limited to a specific task that does not account for distribution shift (Distribution shift is when the system encounters something that differs from the cases it was trained or developed on) eg. grade school math problems
2. Task-specific benchmarsk are limited to a specific task that accounts for distribution such as booking a flight, placing an order on an e-commerce .
3. Domain-general benchmarks aim to measure the ability to perform any task in a given domain , such as web browsing or tool use
4. General-purpose benchmarks measure the accuracy of agents across different domains, such as one agent being able to perform both web browsing and robotics tasks. It is unclear if these are necessary.

It is a good principle that the more general the intended agent, the more held-out set should differ from the training set as detailed in the table below:

[Attached image: Table 1, appropriate holdouts based on level of generality.]

1.
