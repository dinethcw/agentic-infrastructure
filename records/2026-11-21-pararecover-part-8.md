# ParaRecover — original submitted notes, Part 8

Received: 21 November 2026. Original wording preserved below.

---

The first ensures that the benchmark reflects naturally occurring failure patterns in realistic agent rollouts, and the second accounts for error diversity and difficulty

The benchmark is organized into two difficulty levels: LEVEL-1 and LEVEL-2. Level 1 contains both manually selected real agent failures and synthetic failures where the error is restricted to the immediately preceding round of the trajectory. In this setting, the error has not yet propagated across multiple rounds and the agent is mostly required to identify and correct a recent behavior.

That is, if the agent is at step t, Level 1 means the error is in round t - 1, either in the plan it produced or in the results of the tool call in that prior round.

LEVEL-2 is designed to capture more difficult failure cases such as multiple co-existing errors and cross-round error propagation. From real agent trajectories, examples of agent failure where errors are not immediately resolved but propagate to subsequent rounds, or where new errors are introduced later, are extracted. For synthetic errors of this type, the authors randomly injected various error types into downstream rounds of already flawed trajectories.

Thus, LEVEL-2 evaluates not only whether an agent can detect an error, but also whether it can recover under long-horizon corrupted contexts
