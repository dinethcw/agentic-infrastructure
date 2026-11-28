# ParaRecover — original submitted notes, Part 2

Received: 15 November 2026. Original wording preserved below.

---

Definitions:
DAG (Directed Acyclic Graph): Essentially, a graph or process with directed dependencies and no circular dependencies. Eg: Buy ingredients -> Cook dinner -> Eat dinner. The items are nodes and the arrows/connections edges.

As discussed, agent execution is a multi-turn parallel process. Such a process can be formalized through a DAG: G = (V,E) (a DAG G consisting of nodes V and Edges E). Each node v_i \in V denotes a subtask or tool use operation, and each edge (v_i, v_j) \in E indiciates that v_j depends on the completion of v_i.

Under this notation, the prerequisite set of node v_j - i.e the node whose completion v_j relies on Dep(v_j) - can be written as Dep (v_j) = {v_i \in V | (v_i, v_j) \in E). That is, the set of nodes in V v_i such that there exists an edge from v_i to v_j).

A node v_j is executable only when all its dependncies have been satisfied. That is, \forall v_i \ in Dep (v_j), s(v_i) = 1 where s(v_1) \in {0, 1}, and 1 indicates completion.

Part 2.

In fact from now on jsut assume its parts of the same noteset on a paper or something until I say done or at the end or soimething
