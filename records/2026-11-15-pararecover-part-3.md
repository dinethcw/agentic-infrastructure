# ParaRecover — original submitted notes, Part 3

Received: 15 November 2026. Original wording preserved below.

---

Nodes can be grouped into layers depending on their "level" or stage of a dependency structure. For example, a Root might be buying ingredients, and cooking rice and cooking curry are both nodes at the same layer. Agent tool invocations are executed layer-wise, strictly along the topological structure of the DAG (i.e layer by layer in order of the layers based on the direction of the edge).

Beginning from the root, the graph partitions into heirarchical layers. The first layer depends on the root, the second layer on the first, etc.

In any given round (i.e, any given cycle of an agent choosing actions, executing them, and retieving the results), the depth of layer reached (topological depth) is non-deterministic because of the agents' own non-determinism in decisions and also the non-determinism of decision outcomes (eg tool calls). This non-determinism means that an agent cannot infer its progress ffrom inspecting round number alone - rather, it must dynamically infer its execution state (i.e determine which tasks have succeeded, failed or are pending and thus determine which tasks are next).
