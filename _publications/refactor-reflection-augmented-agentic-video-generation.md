---
title: "ReFactor: Reflection-Augmented Agentic Video Generation"
collection: publications
category: conferences
year: 2027
date: 2027-05-02
suppress_date_meta: true
authors: "Hohei Chan, Mingxuan Zhu, Shiyuan Liu, Xin Wu, Jiexin Wang, Yi Cai, Junying Chen, and Mengchen Zhao"
venue_short: "ICLR"
venue: "The Fifteenth International Conference on Learning Representations"
paperurl: "https://arxiv.org/pdf/2612.30972"
arxivurl: "https://arxiv.org/abs/2612.30972"
citation: 'Chan, H., Zhu, M., Liu, S., Wu, X., Wang, J., Cai, Y., Chen, J., &amp; Zhao, M. (2027). &quot;ReFactor: Reflection-Augmented Agentic Video Generation.&quot; <i>The Fifteenth International Conference on Learning Representations</i>.'
excerpt: "In narrative video generation scenarios, we propose a reflection-augmented agentic framework trained with SFT and reflection-anchored RL to adaptively inspect outputs and recover from failures."
paper_abstract: >
  Narrative video generation requires coordinating multiple tools and adapting subsequent operations to intermediate outputs. Existing approaches typically rely on fixed pipelines or one-shot plans, which often fail when generated outputs deviate from expectations and lack mechanisms for autonomous recovery. We propose ReFactor, a multi-turn agentic framework that formulates narrative video generation as a Markov decision process: At each step, the agent selects a tool call conditioned on the narrative prompt, execution history, and generated artifacts to maximize narrative completeness. Since video generation requires multiple sequential tool calls without informative feedback, the ability to reflection becomes crucial for agents to inspect generated artifacts, diagnose failures, and guide corrective actions. To enhance the agent's reflection ability, we construct 21K reflection-augmented trajectories grounded in actual tool executions and enriched with evaluator-accepted repair demonstrations for SFT. We further develop an agentic RL approach that introduces a reflection-anchored process reward to measure the relative quality improvements from intermediate repairs. This provides denser supervision for learning when and how to reflect across tasks of varying difficulties. On StoryEval, ReFactor achieves an 18.9% relative improvement in narrative completion over the strongest baseline. Beyond this gain, RL makes the policy learn selective reflection, cutting reflection frequency on easy prompts from 0.32 to 0.13 while raising it on hard prompts from 0.46 to 0.61 relative to the SFT policy, with scorer-defined repair success improving in both groups.
bibtex: |
  @inproceedings{chan2027refactor,
    title={ReFactor: Reflection-Augmented Agentic Video Generation},
    author={Chan, Hohei and Zhu, Mingxuan and Liu, Shiyuan and Wu, Xin and Wang, Jiexin and Cai, Yi and Chen, Junying and Zhao, Mengchen},
    booktitle={The Fifteenth International Conference on Learning Representations},
    year={2027},
    eprint={2612.30972},
    archivePrefix={arXiv},
    url={https://arxiv.org/abs/2612.30972}
  }
---

Related links:
- [arXiv](https://arxiv.org/abs/2612.30972)
- [PDF](https://arxiv.org/pdf/2612.30972)
