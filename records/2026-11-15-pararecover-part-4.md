# ParaRecover — original submitted notes, Part 4

Received: 15 November 2026. Original wording preserved below.

---

At each interaction step t (i.e which number decision the agent is on), the agent retreivews the partially executed DAG G^(t-1) from the previous round. (when its about to make its t-th decision, it retrieves the DAG after the t-1-th decision, along with the execution observations O^(t) from the recently invokde tools (i.e obsevrations - the result of tool calls - chosen at decision t-1.

A critical capability required of the agent is to deduce the executable frontier (i.e set of nodes which are ready to be executed now) for the current round. This frontier, denoted F^t, comprises all pending nodes whose prerequisite dependencies have been strictly satisfied.

The core objective of the agent at step t is multi-faceted . It must analyze the structural correctness of the preceding DAG, identify the target nodes within F^(t) (the nodes within the Frontier the agent decides to execute next), and evaluate the observations O^(t) to determine which tool calls succeeded or failed.

To formalize this diagnostic reflection, the paper constrains the agent to a Chain-of-Thought reasoning paradigm. That is, the agent A_\theta is prompted to generate a textual reflection \tau^(t) followed by an updated graph G^(t), defined as the mapping:

 (\tau^(t), G^t) = A_\theta(G^(t-1), O^(t)). Basically the agent reflects and produces a new graph based on the graph as of its last decision point as well as the collection of the results of its tool calls.
