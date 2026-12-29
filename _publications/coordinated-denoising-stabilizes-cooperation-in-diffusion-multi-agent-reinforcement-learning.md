---
title: "Coordinated Denoising Stabilizes Cooperation in Diffusion Multi-Agent Reinforcement Learning"
collection: publications
category: conferences
year: 2027
date: 2027-05-01
suppress_date_meta: true
authors: "Antao Xiang, Hohei Chan, Jiexin Wang, Ningning Ding, Huiping Zhuang, Deheng Ye, and Mengchen Zhao"
venue_short: "ICLR"
venue: "The Fifteenth International Conference on Learning Representations"
paperurl: "https://arxiv.org/pdf/2612.40912"
arxivurl: "https://arxiv.org/abs/2612.40912"
citation: 'Xiang, A., Chan, H., Wang, J., Ding, N., Zhuang, H., Ye, D., &amp; Zhao, M. (2027). &quot;Coordinated Denoising Stabilizes Cooperation in Diffusion Multi-Agent Reinforcement Learning.&quot; <i>The Fifteenth International Conference on Learning Representations</i>.'
excerpt: "In offline cooperative multi-agent RL scenarios, we propose a diffusion-based framework that guides intermediate denoising steps with centralized coordination critics while preserving decentralized execution."
paper_abstract: >
  Diffusion policies are promising for cooperative multi-agent reinforcement learning (MARL) because they can represent multimodal joint action distributions. However, existing methods supervise only the final executed action, leaving intermediate denoising steps unguided. This causes poor coordination when agents execute their denoising processes independently. We propose DiMAC, a novel diffusion-based offline MARL framework that injects centralized coordination supervision directly into the denoising process. The core component is a Denoising Process Critic (DPC) that evaluates intermediate denoising states according to their expected contribution to the eventual coordinated joint action. DiMAC further employs coalition value decomposition to translate centralized process values into decentralized agent-wise and pairwise guidance signals, along with reliability weighting to emphasize more stable denoising steps. This design preserves the Centralized Training with Decentralized Execution (CTDE) paradigm while optimizing coordination throughout the entire action generation process. Experiments on MPE and SMAC benchmarks show that DiMAC substantially outperforms prior offline MARL and diffusion-based methods.
bibtex: |
  @inproceedings{xiang2027dimac,
    title={Coordinated Denoising Stabilizes Cooperation in Diffusion Multi-Agent Reinforcement Learning},
    author={Xiang, Antao and Chan, Hohei and Wang, Jiexin and Ding, Ningning and Zhuang, Huiping and Ye, Deheng and Zhao, Mengchen},
    booktitle={The Fifteenth International Conference on Learning Representations},
    year={2027},
    eprint={2612.40912},
    archivePrefix={arXiv},
    url={https://arxiv.org/abs/2612.40912}
  }
---

Related links:
- [arXiv](https://arxiv.org/abs/2612.40912)
- [PDF](https://arxiv.org/pdf/2612.40912)
