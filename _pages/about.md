---
layout: home
permalink: /
title:
author_profile: false
excerpt: "M.S. student at SCUT focusing on Multimodal Agent (including video generation and understanding)."
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}

<section class="home-hero">
  <div class="home-hero__aside">
    <figure class="home-portrait">
      <img src="{{ base_path }}/images/profile.png?v=20261203b" alt="Hohei Chan">
    </figure>
    <div class="home-social-icons" aria-label="Profile links">
      <a class="home-icon-btn" href="mailto:hoheichanchx@gmail.com" aria-label="Email" title="Email">
        <i class="fas fa-envelope" aria-hidden="true"></i>
      </a>
      <a class="home-icon-btn" href="https://scholar.google.com/citations?hl=zh-CN&user=FJvUjiIAAAAJ" target="_blank" rel="noopener" aria-label="Google Scholar" title="Google Scholar">
        <svg class="home-icon-svg" width="16" height="16" viewBox="0 0 24 24" aria-hidden="true"><path d="M5.242 13.769L0 9.5 12 0l12 9.5-5.242 4.269C17.548 11.249 14.978 9.5 12 9.5c-2.977 0-5.548 1.748-6.758 4.269zM12 10a7 7 0 1 0 0 14 7 7 0 0 0 0-14z"/></svg>
      </a>
      <a class="home-icon-btn" href="https://github.com/Chancc235" target="_blank" rel="noopener" aria-label="GitHub" title="GitHub">
        <svg class="home-icon-svg" width="16" height="16" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12"/></svg>
      </a>
    </div>
  </div>

  <div class="home-hero__content">
    <h1>Hohei Chan</h1>
    <p class="home-hero__subtitle">陈浩熙 (Haoxi Chen)</p>
    <p class="home-hero__lead">
      I am an M.S. student at <a href="https://www.scut.edu.cn/en/">South China University of Technology</a>,
      supervised by Prof. <a href="https://batmanzzmc.github.io/">Mengchen Zhao</a>.
      I also earned my B.S. there.
      Previously, I was a research intern at <a href="https://kling.ai/">KlingAI</a>,
      supervised by <a href="https://longo11070001.github.io/">Yuanxing Zhang</a> and <a href="https://scholar.google.com/citations?user=EtVHsgcAAAAJ&hl=en">Hangyu Mao</a>.
    </p>
    <p class="home-hero__lead">
      My research centers on <strong>Multimodal Agents</strong>.
      I focus on both the agent harness (including tool orchestration, memory, reflection, and feedback loops) and post-training methods such as SFT and RL.
      Together, these help agents reason, make decisions, and self-improve, and I am especially interested in applying them to video generation and understanding.
      Before moving into multimodal settings, I worked on offline multi-agent collaboration, which shaped my foundation in sequential decision-making.
    </p>
    <p class="home-hero__lead">
      I am always happy to connect with researchers and teams working on related problems.
      Feel free to reach out at <a href="mailto:hoheichanchx@gmail.com">hoheichanchx@gmail.com</a> for research discussions or potential collaborations!
    </p>
  </div>
</section>

<main class="home-stack" aria-label="Homepage content">
  <section class="home-card">
    <header class="card-heading">
      <h2>Publications</h2>
    </header>
    <div class="work-list">
      <article class="work-item">
        <div class="work-item__body">
          <h3>ReFactor: Reflection-Augmented Agentic Video Generation <span class="home-venue-badge home-venue-badge--iclr">ICLR 2027</span></h3>
          <p class="work-item__meta"><strong>Hohei Chan</strong>, Mingxuan Zhu, Shiyuan Liu, Xin Wu, Jiexin Wang, Yi Cai, Junying Chen, and Mengchen Zhao</p>
          <div class="home-pub-actions">
            <a class="home-pub-link home-pub-link--pdf" href="https://arxiv.org/pdf/2612.30972" target="_blank" rel="noopener">PDF</a>
            <input class="home-tldr-input" id="home-tldr-refactor" type="checkbox">
            <label class="home-pub-link" for="home-tldr-refactor">TLDR</label>
            <div class="home-tldr">
              In narrative video generation scenarios, we propose a reflection-augmented agentic framework trained with SFT and reflection-anchored RL to adaptively inspect outputs and recover from failures.
            </div>
          </div>
        </div>
      </article>

      <article class="work-item">
        <div class="work-item__body">
          <h3>Coordinated Denoising Stabilizes Cooperation in Diffusion Multi-Agent Reinforcement Learning <span class="home-venue-badge home-venue-badge--iclr">ICLR 2027</span></h3>
          <p class="work-item__meta">Antao Xiang, <strong>Hohei Chan</strong>, Jiexin Wang, Ningning Ding, Huiping Zhuang, Deheng Ye, and Mengchen Zhao</p>
          <div class="home-pub-actions">
            <a class="home-pub-link home-pub-link--pdf" href="https://arxiv.org/pdf/2612.40912" target="_blank" rel="noopener">PDF</a>
            <input class="home-tldr-input" id="home-tldr-dimac" type="checkbox">
            <label class="home-pub-link" for="home-tldr-dimac">TLDR</label>
            <div class="home-tldr">
              In offline cooperative multi-agent RL scenarios, we propose a diffusion-based framework that guides intermediate denoising steps with centralized coordination critics while preserving decentralized execution.
            </div>
          </div>
        </div>
      </article>

      <article class="work-item">
        <div class="work-item__body">
          <h3>Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation <span class="home-venue-badge home-venue-badge--aaai">AAAI 2027</span></h3>
          <p class="work-item__meta"><strong>Hohei Chan</strong>, Mingxuan Zhu, Shiyuan Liu, Yuanxing Zhang, and Mengchen Zhao</p>
          <div class="home-pub-actions">
            <a class="home-pub-link home-pub-link--pdf" href="https://arxiv.org/pdf/2612.01465" target="_blank" rel="noopener">PDF</a>
            <input class="home-tldr-input" id="home-tldr-memoria" type="checkbox">
            <label class="home-pub-link" for="home-tldr-memoria">TLDR</label>
            <div class="home-tldr">
              In compositional video generation scenarios, we propose a memory-augmented prompt repair framework that accumulates past failure-repair experiences at test time to improve complex instruction following.
            </div>
          </div>
        </div>
      </article>

      <article class="work-item">
        <div class="work-item__body">
          <h3>VARI: Robust Text-to-Video Generation via Group-Structured Intent Alignment <span class="home-venue-badge home-venue-badge--aaai">AAAI 2027</span></h3>
          <p class="work-item__meta">Mingxuan Zhu*, <strong>Hohei Chan*</strong>, Shiyuan Liu, Yuanxing Zhang, and Lu Chen <span class="home-equal-note">(* Equal contribution)</span></p>
          <div class="home-pub-actions">
            <a class="home-pub-link home-pub-link--pdf" href="https://arxiv.org/pdf/2610.18189" target="_blank" rel="noopener">PDF</a>
            <input class="home-tldr-input" id="home-tldr-vari" type="checkbox">
            <label class="home-pub-link" for="home-tldr-vari">TLDR</label>
            <div class="home-tldr">
              In text-to-video generation scenarios, we propose a post-training alignment framework that jointly optimizes across equivalent prompt phrasings to enable consistent and robust video generation.
            </div>
          </div>
        </div>
      </article>

      <article class="work-item">
        <div class="work-item__body">
          <h3>PADiff: Predictive and Adaptive Diffusion Policies for Ad Hoc Teamwork <span class="home-venue-badge home-venue-badge--aaai">AAAI 2026</span></h3>
          <p class="work-item__meta"><strong>Hohei Chan</strong>, Xinzhi Zhang, Antao Xiang, Weinan Zhang, and Mengchen Zhao</p>
          <div class="home-pub-actions">
            <a class="home-pub-link home-pub-link--pdf" href="https://arxiv.org/pdf/2511.07260" target="_blank" rel="noopener">PDF</a>
            <input class="home-tldr-input" id="home-tldr-padiff" type="checkbox">
            <label class="home-pub-link" for="home-tldr-padiff">TLDR</label>
            <div class="home-tldr">
              In offline multi-agent collaboration scenarios, we propose a diffusion-based decision framework that enables the modeling of various collaboration modes for unknown teammate agents.
            </div>
          </div>
        </div>
      </article>

      <article class="work-item">
        <div class="work-item__body">
          <h3>Ad Hoc Teamwork via Offline Goal-Based Decision Transformers <span class="home-venue-badge home-venue-badge--icml">ICML 2025</span></h3>
          <p class="work-item__meta">Xinzhi Zhang, <strong>Hohei Chan</strong>, Deheng Ye, Yi Cai, and Mengchen Zhao</p>
          <div class="home-pub-actions">
            <a class="home-pub-link home-pub-link--pdf" href="https://raw.githubusercontent.com/mlresearch/v267/main/assets/zhang25h/zhang25h.pdf" target="_blank" rel="noopener">PDF</a>
            <input class="home-tldr-input" id="home-tldr-taget" type="checkbox">
            <label class="home-pub-link" for="home-tldr-taget">TLDR</label>
            <div class="home-tldr">
              In offline multi-agent collaboration scenarios, we propose a transformer-based hierarchical sequence decision-making framework that enables rapid adaptation to unknown teammate agents.
            </div>
          </div>
        </div>
      </article>
    </div>
  </section>

  <section class="home-card">
    <header class="card-heading">
      <h2>Experience</h2>
    </header>
    <div class="timeline-list">
      <div class="timeline-row">
        <span class="timeline-row__date">2025.9 – 2026.9</span>
        <div class="timeline-row__main">
          <strong>Research Intern</strong><span class="timeline-row__sep">·</span><span class="timeline-row__org">KlingAI Research</span>
        </div>
      </div>
    </div>
  </section>

  <section class="home-card">
    <header class="card-heading">
      <h2>Education</h2>
    </header>
    <div class="timeline-list">
      <div class="timeline-row">
        <span class="timeline-row__date">2026.9 – Present</span>
        <div class="timeline-row__main">
          <strong>M.S. Student</strong><span class="timeline-row__sep">·</span><span class="timeline-row__org">South China University of Technology</span>
        </div>
      </div>
      <div class="timeline-row">
        <span class="timeline-row__date">2022.9 – 2026.6</span>
        <div class="timeline-row__main">
          <strong>B.S. Student</strong><span class="timeline-row__sep">·</span><span class="timeline-row__org">South China University of Technology</span>
        </div>
      </div>
    </div>
  </section>

  <div class="home-split-grid">
    <section class="home-card">
      <header class="card-heading">
        <h2>Awards</h2>
      </header>
      <div class="timeline-list">
        <div class="timeline-row timeline-row--compact">
          <span class="timeline-row__date">2025</span>
          <div class="timeline-row__main">
            <strong>National Scholarship</strong>
          </div>
        </div>
        <div class="timeline-row timeline-row--compact">
          <span class="timeline-row__date">2024</span>
          <div class="timeline-row__main">
            <strong>Tencent Scholarship</strong><span class="timeline-row__sep">·</span><span class="timeline-row__org">Grand Prize, Top 2%</span>
          </div>
        </div>
      </div>
    </section>

    <section class="home-card">
      <header class="card-heading">
        <h2>Supervisor</h2>
      </header>
      <div class="timeline-list">
        <div class="timeline-row timeline-row--compact">
          <span class="timeline-row__date">2024 – Present</span>
          <div class="timeline-row__main">
            <strong>Prof. <a href="https://batmanzzmc.github.io/">Mengchen Zhao</a></strong>
          </div>
        </div>
      </div>
    </section>
  </div>
</main>
