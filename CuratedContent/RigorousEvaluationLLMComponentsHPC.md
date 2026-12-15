
# Rigorous Evaluation of LLM Components in HPC Research

<!--deck text start-->
Evaluate LLM components in research with the same rigor as any other scientific experiment.
<!--deck text end-->

#### Contributed by [Caetano Melone](https://github.com/cmelone)
#### Publication date: Dec 14, 2026

Resource information | Details
:--- | :---
Presenters | Daniel Nichols (LLNL), Abhinav Bhatele (University of Maryland), Harshitha Menon (LLNL)
Tutorial materials | [parallelcodefoundry.github.io/tutorials/sc-2026-llm-eval](https://parallelcodefoundry.github.io/tutorials/sc-2026-llm-eval)

LLMs are now used in HPC research for code generation, translation, debugging, and workflow orchestration.
Their outputs are non-deterministic and sensitive to prompts and context, so results can be misleading.
Presented at Supercomputing 2026 in Chicago, this tutorial proposes a practical framework for evaluating and reporting LLM components in this area of HPC research.
The tutorial covers sources of LLM randomness, pitfalls such as cherry picking and benchmark leakage, and the importance of transparency through cost reporting and agent traces.
The presenters also discuss when and how to add human validation, in addition to sensible advice for baseline and ablation design.

The tutorial's examples, drawn from common MPI, OpenMP, and GPU porting tasks, show how easily a result can overstate what was achieved.
For instance, in the case of 100 LLM-generated GPU stencil kernels, 60 failed correctness checks and 30 were slower than before. A 2x average speedup from 10 faster kernels could be claimed, but would mask the model's failures in generating correct code in other cases.
Human involvement in the evaluation of HPC tasks is another potential pitfall: if an agent claims to port ten applications to a new GPU platform that required manual repair during the build process, leaving those fixes out of the narrative would exaggerate the autonomy of the workflow.

For researchers studying the behavior of LLMs for HPC tasks, this tutorial's proposed framework sets a useful standard for quality research by outlining the details necessary for reproducibility, practical usage, and the monetary cost of using LLMs with any proposed methods.

Materials, including the slide deck, interactive examples, and other details, are available at the [tutorial site](https://parallelcodefoundry.github.io/tutorials/sc-2026-llm-eval/).

<!---
Publish: yes
Pinned: no
Topics: AI for better development, Testing, High-performance computing (HPC), Reproducibility
RSS update: 2026-12-14
--->
