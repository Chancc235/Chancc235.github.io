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
  <figure class="home-portrait">
    <img src="{{ base_path }}/images/profile.png?v=20261203b" alt="Hohei Chan">
  </figure>

  <div class="home-hero__content">
    <h1>Hohei Chan</h1>
    <p class="home-hero__subtitle">陈浩熙 (Haoxi Chen)</p>
    <p class="home-hero__lead">
      I am an M.S. student at <a href="https://www.scut.edu.cn/en/">South China University of Technology</a>,
      advised by Prof. <a href="https://batmanzzmc.github.io/">Mengchen Zhao</a>.
      Previously, I was a research intern at <a href="https://kling.ai/">KlingAI</a>,
      supervised by <a href="https://longo11070001.github.io/">Yuanxing Zhang</a> and <a href="https://scholar.google.com/citations?user=EtVHsgcAAAAJ&hl=en">Hangyu Mao</a>.
    </p>
    <p class="home-hero__lead">
      My research focuses on <strong>Multimodal Agent</strong> (including video generation and understanding).
      Feel free to reach out if you would like to discuss research or collaborate!
    </p>
    <div class="home-links" aria-label="Profile links">
      <a class="home-link-pill" href="mailto:hoheichanchx@gmail.com">
        <i class="fas fa-envelope" aria-hidden="true"></i>
        <span>Email</span>
      </a>
      <a class="home-link-pill" href="https://scholar.google.com/citations?hl=zh-CN&user=FJvUjiIAAAAJ" target="_blank" rel="noopener">
        <svg class="home-pill-icon" viewBox="0 0 24 24" aria-hidden="true"><path d="M5.242 13.769L0 9.5 12 0l12 9.5-5.242 4.269C17.548 11.249 14.978 9.5 12 9.5c-2.977 0-5.548 1.748-6.758 4.269zM12 10a7 7 0 1 0 0 14 7 7 0 0 0 0-14z"/></svg>
        <span>Google Scholar</span>
      </a>
    </div>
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
          <h3>Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation <span class="home-venue-badge home-venue-badge--aaai">AAAI 2027</span></h3>
          <p class="work-item__meta"><strong>Hohei Chan</strong>, Mingxuan Zhu, Shiyuan Liu, Yuanxing Zhang, and Mengchen Zhao</p>
          <div class="home-pub-actions">
            <a class="home-pub-link home-pub-link--pdf" href="{{ base_path }}/files/aaai2027-memoria.pdf" target="_blank" rel="noopener">PDF</a>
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
            <a class="home-pub-link home-pub-link--pdf" href="{{ base_path }}/files/aaai2027-vari.pdf" target="_blank" rel="noopener">PDF</a>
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
            <a class="home-pub-link home-pub-link--pdf" href="{{ base_path }}/files/aaai2026-padiff.pdf" target="_blank" rel="noopener">PDF</a>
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
            <a class="home-pub-link home-pub-link--pdf" href="{{ base_path }}/files/icml2025-taget.pdf" target="_blank" rel="noopener">PDF</a>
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
          <strong>Research Intern</strong><span class="timeline-row__sep">·</span><span class="timeline-row__org">KlingAI</span>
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
      </div>
    </section>

    <section class="home-card">
      <header class="card-heading">
        <h2>Advisor</h2>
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
