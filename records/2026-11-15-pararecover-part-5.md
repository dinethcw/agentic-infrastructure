# ParaRecover — original submitted notes, Part 5

Received: 15 November 2026. Original wording preserved below.

---

The paper sources tasks from BUTTON (Chen et. al. 2024) to build its evaluation benchmark ParaRecover.  BUTTON is a essentially a complex task-and-trajectory generator useful for training multi-turn models or in this case evaluating them. It constructs these complex trajectories by introducing dependencies among diverse atomic tasks - a construction which naturally aligns with the edges and sub task nodes in DAG planning. The tool agent-based simulation environment is similarly borrowed. from Chen et. al 2024a (that is, they borrow the approach of using another AI model/agent to simulate the tools' responses. Basically this is a separate agent simulating the tool and replying to the agent-in-question's tool calls.
