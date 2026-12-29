---
title: "Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation"
collection: publications
category: conferences
year: 2027
date: 2027-02-02
suppress_date_meta: true
authors: "Hohei Chan, Mingxuan Zhu, Shiyuan Liu, Yuanxing Zhang, and Mengchen Zhao"
venue_short: "AAAI"
venue: "Proceedings of the 41st AAAI Conference on Artificial Intelligence"
paperurl: "https://arxiv.org/pdf/2612.01465"
arxivurl: "https://arxiv.org/abs/2612.01465"
citation: 'Chan, H., Zhu, M., Liu, S., Zhang, Y., &amp; Zhao, M. (2027). &quot;Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation.&quot; <i>Proceedings of the 41st AAAI Conference on Artificial Intelligence</i>.'
excerpt: "In compositional video generation scenarios, we propose a memory-augmented prompt repair framework that accumulates past failure-repair experiences at test time to improve complex instruction following."
paper_abstract: >
  Recent video generators produce visually compelling clips but remain unreliable at following compositional instructions involving multiple interacting elements. One key contributing factor is prompt-form sensitivity: semantically equivalent prompts can elicit substantially different responses from the same frozen generator. Existing methods either rewrite prompts without observing the generated video or diagnose each video without storing reusable repair experience in an explicit external memory. We introduce Memoria, a memory-augmented framework that exploits recurring repair patterns across related failure conditions by formulating test-time prompt repair as cross-sample experience accumulation. Memoria uses temporally localized diagnosis, induces condition-qualified experience from before-after repair evidence, and consolidates repeatedly supported directions into memory rules while withholding conflicting evidence. At inference, it applies only rules whose conditions match a newly diagnosed failure. Across T2V and I2V benchmarks, Memoria consistently improves compositional instruction following, with relative gains of up to 16.8% and 26.0%, respectively, over the state-of-the-art prompt enhancement baseline.
bibtex: |
  @inproceedings{chan2027memoria,
    title={Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation},
    author={Chan, Hohei and Zhu, Mingxuan and Liu, Shiyuan and Zhang, Yuanxing and Zhao, Mengchen},
    booktitle={Proceedings of the 41st AAAI Conference on Artificial Intelligence},
    year={2027},
    eprint={2612.01465},
    archivePrefix={arXiv},
    url={https://arxiv.org/abs/2612.01465}
  }
---

We introduce Memoria, a memory-augmented test-time prompt repair framework that exploits recurring repair patterns across related failure conditions by formulating test-time prompt repair as cross-sample experience accumulation.

Related links:
- [arXiv](https://arxiv.org/abs/2612.01465)
- [PDF](https://arxiv.org/pdf/2612.01465)
