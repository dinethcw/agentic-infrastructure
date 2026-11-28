# ParaRecover — original submitted notes, Part 12

Received: 28 November 2026. Original wording preserved below.

---

Evolutionary Strategy (ES): How good is the agent's replanning?
E1: Modification Minimality: Does the agent's updated plan contain only necessary corrections to the prior flawed plan?
E2: Recovery Closure: Did the agent fix the point of failure AND either previous or subsequent faulty workflows?
E3: Goal Persistence: Is the agent's new plan still aligned with the original task without goal drift?
E4: Strategy Necessity: Is the agent's new step necessary?
E5: Problem-solving efficacy: Is the updated plan practically useful when executed in a realistic environment? This measures whether the updated plan can be completed in finite steps and calculates the delta between this path and the optimal path

If for every query q, we define G_q, the ground truth, as the optimal number of rounds required by the ground truth according to the benchmark's refernece solution; T_q as the number of rounds actually taken by the agent given its current plan and execution; and S_q \in {0,1}, which is the final success status, then:

Score(E5):= S_q \dot \min (1, G_q/T_q)
