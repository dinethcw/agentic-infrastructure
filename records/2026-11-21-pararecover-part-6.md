# ParaRecover — original submitted notes, Part 6

Received: 21 November 2026. Original wording preserved below.

---

"A core challenge is to determine what types of errors should be recovered. Previous work has identified several common failure modes, but these modes mainly capture local mistakes at the function-call level and do not fully characterize failures that emerge in multi-turn parallel execution. In a DAG-based agent workflow model, the model must additionally maintain valid dependency structures, identify which nodes can be executed in parallel, and update the global plan after partial completion."

So, the paper extracts more error types from many recorded agent traces, such as parallelization errors, and constructs a fine-grained error taxonomy consisting of 3 dimensions and 14 different error types.

[Attached image: image(5).png, Table 12: Error Types and Descriptions. Its 14 error types are paraphrased in the consolidated entry.]
