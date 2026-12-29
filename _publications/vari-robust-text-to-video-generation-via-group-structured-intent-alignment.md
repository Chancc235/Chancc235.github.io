---
title: "VARI: Robust Text-to-Video Generation via Group-Structured Intent Alignment"
collection: publications
category: conferences
year: 2027
date: 2027-02-01
suppress_date_meta: true
authors: "Mingxuan Zhu*, Hohei Chan*, Shiyuan Liu, Yuanxing Zhang, and Lu Chen"
equal_contribution: true
venue_short: "AAAI"
venue: "Proceedings of the 41st AAAI Conference on Artificial Intelligence"
paperurl: "https://arxiv.org/pdf/2610.18189"
arxivurl: "https://arxiv.org/abs/2610.18189"
citation: 'Zhu, M.*, Chan, H.*, Liu, S., Zhang, Y., &amp; Chen, L. (2027). &quot;VARI: Robust Text-to-Video Generation via Group-Structured Intent Alignment.&quot; <i>Proceedings of the 41st AAAI Conference on Artificial Intelligence</i>.'
excerpt: "In text-to-video generation scenarios, we propose a post-training alignment framework that jointly optimizes across equivalent prompt phrasings to enable consistent and robust video generation."
paper_abstract: >
  Modern text-to-video (T2V) models generate visually compelling videos, yet meaning-preserving changes in prompt wording can substantially alter semantic realization and overall quality. Existing prompt rewriting modifies the inference input, whereas conventional post-training constructs supervision from one prompt formulation at a time; neither explicitly optimizes reliability across equivalent forms. We introduce VARI (Verified Alignment over Representations of Intent), a group-structured framework that treats automatically verified formulations of the same visual intent as a shared supervision unit. VARI builds matched form-seed rollout pools, cross-scores each video against all forms, and applies a wording-independent structured intent audit to identify valid realizations and hard semantic failures. Group-Consistent Distillation (GCD) aligns every verified form with interchangeable valid realizations, while Form-Contrastive Flow-DPO (FC-DPO) learns group-level preferences from audited positive-negative pairs, prioritizing same-seed, different-form contrasts. On HunyuanVideo-1.5, VARI attains the highest T2V-CompBench, VBench, and StoryEval scores among the evaluated methods. On prompt-form extensions of T2V-CompBench and VBench, it improves weakest-form alignment over the strongest prompt-level baselines by 2.45 and 3.55 points and reduces cross-form drop by 30.5% and 32.2%, respectively, while preserving visual quality. Human evaluation, natural-caption controls, prompt-enhancement experiments, diversity analyses, and transfer to LTX-2.3 further support the robustness and transferability of these gains, while VARI requires no additional inference-time module.
bibtex: |
  @inproceedings{zhu2027vari,
    title={VARI: Robust Text-to-Video Generation via Group-Structured Intent Alignment},
    author={Zhu, Mingxuan and Chan, Hohei and Liu, Shiyuan and Zhang, Yuanxing and Chen, Lu},
    booktitle={Proceedings of the 41st AAAI Conference on Artificial Intelligence},
    year={2027},
    eprint={2610.18189},
    archivePrefix={arXiv},
    url={https://arxiv.org/abs/2610.18189}
  }
---

We introduce VARI (Verified Alignment over Representations of Intent), a group-structured framework that treats automatically verified formulations of the same visual intent as a shared supervision unit to improve text-to-video generation robustness.

Related links:
- [arXiv](https://arxiv.org/abs/2610.18189)
- [PDF](https://arxiv.org/pdf/2610.18189)
