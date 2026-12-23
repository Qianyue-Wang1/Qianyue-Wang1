---
permalink: /
title: ""
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
## 🙋‍♂️ Hi! I’m Qianyue.


I am a 3-year master’s student in <img src="assets/images/scut.png" alt="" width="20" height="20" style="display:inline; vertical-align:middle;"> Software Engineering at South China University of Technology (SCUT), advised by [Prof. Mingkui Tan](https://tanmingkui.github.io/). I received my B.Eng. in Software Engineering from SCUT in 2024. 

**As a researcher**, I aim to develop simple and effective methods for addressing real-world challenges. My research focuses on human–LLM collaboration along two complementary topics:
- **Augmenting Human Cognition with LLMs.** Explore how to structure LLM reasoning and generate meaningful explanations to improve the interpretability and efficiency of complex reasoning.
- **Human–LLM Collaborative Reasoning.** Explore the efficient interaction mechanisms that enable people to understand, intervene in, and guide LLM reasoning as it unfolds, preserving human autonomy in increasingly capable LLM-based systems.

My long-term goal is to make **LLMs** serve as **trustworthy assistants**, augmenting human capabilities rather than replacing people.

<figure class="research-map">
  <a href="my_personal_introduction/research_map.png" aria-label="View full-size research journey map">
    <img src="my_personal_introduction/research_map.png" alt="Research journey map: from trustworthy government question answering and long-form generation to test-time knowledge enhancement, writing-time evidence construction, interactive reasoning, and future human–LLM collaboration." width="1670" height="942" loading="lazy">
  </a>
</figure>

**As a programmer**, I use increasingly capable LLMs to **turn ideas that once existed only in my head into working systems**. Feel free to explore the **practical tools** I have open-sourced on my [GitHub](https://github.com/Qianyue-Wang1). Most grew out of specific challenges I encountered in everyday life or research, and so far, I am their primary user. If any of them help you, or if you have suggestions for improvement, please let me know.

**As a living human being**, I enjoy playing simple computer games like Snake and LinkedIn’s Zip, playing tennis, and exploring good food.

<a href="mailto:amandawang12138@gmail.com" style="color: #2f80c9;">Feel free to reach out for a collaboration or just a cup of coffee! ☕</a>


## 🔥 Recent News

<div style="max-height: 300px; overflow-y: auto; padding: 0;">
  <ul style="list-style-type: none; margin: 0; padding: 0;">
    <li>2026: One paper on test-time intervention for efficient deep reasoning is accepted by <strong>ICML 2026</strong>.</li>
    <li>2026: One paper on trustworthy government question answering is published in the <strong>Journal of Software</strong>.</li>
    <li>2025: One paper on long-form story generation appears at <strong>NAACL 2025</strong>.</li>
  </ul>
</div>


## 📝 Publications

Check the full list on [Google Scholar](https://scholar.google.com/citations?hl=en&user=AsLKc_gAAAAJ). Selected papers and preprints are listed in reverse chronological order.

{% include base_path %}
<link rel="stylesheet" href="{{ base_path }}/assets/css/publication-filter.css">

<div id="research-publications">
  <div class="publication-filters" role="group" aria-label="Filter publications by research direction" hidden>
    <button type="button" data-publication-filter="all" aria-pressed="true" aria-controls="publication-results">All</button>
    <button type="button" data-publication-filter="collaboration" aria-pressed="false" aria-controls="publication-results">Human–LLM Collaborative Reasoning and Interaction</button>
    <button type="button" data-publication-filter="generation" aria-pressed="false" aria-controls="publication-results">Controllable Content Generation</button>
    <button type="button" data-publication-filter="knowledge" aria-pressed="false" aria-controls="publication-results">Test-time Knowledge Enhancement</button>
  </div>
  <p class="publication-filter-status" role="status" aria-live="polite" aria-atomic="true" hidden></p>
  <div id="publication-results">
    <article class="publication-entry" data-publication-entry data-publication-direction="collaboration" aria-labelledby="publication-cgi-title">
      <a class="publication-figure" href="https://arxiv.org/abs/2601.11252" aria-label="Open paper: Intervene When It Doubts">
        <img src="{{ base_path }}/images/publications/cgi.jpg" alt="Method diagram for conjunction-guided interactive reasoning" loading="lazy">
      </a>
      <div class="publication-details">
        <h3 id="publication-cgi-title"><a href="https://arxiv.org/abs/2601.11252">Intervene When It Doubts: Conjunction-Guided Interactive Reasoning</a></h3>
        <p><strong>Qianyue Wang</strong>, Jinwu Hu, Zhiquan Wen, Bolin Chen, Huanxiang Lin, Yaofo Chen, Yu Rong, Yuanqing Li, Mingkui Tan.</p>
        <p class="publication-meta">ICML, 2026.</p>
        <p class="publication-links"><a href="https://arxiv.org/abs/2601.11252">Paper</a></p>
      </div>
    </article>

    <article class="publication-entry" data-publication-entry data-publication-direction="knowledge" aria-labelledby="publication-government-title">
      <a class="publication-figure" href="https://doi.org/10.13328/j.cnki.jos.007435" aria-label="Open paper: Towards Trustworthy Government Q&A">
        <img src="{{ base_path }}/images/publications/government-qa.jpg" alt="Method diagram for trustworthy government question answering" loading="lazy">
      </a>
      <div class="publication-details">
        <h3 id="publication-government-title"><a href="https://doi.org/10.13328/j.cnki.jos.007435">Towards Trustworthy Government Q&amp;A based on Large Language Model</a></h3>
        <p><strong>Qianyue Wang</strong>, Jinwu Hu, Yufeng Wang, Yu Hu, Haoran Gao, Zhouqiang Qiu, Mingui Tan.</p>
        <p class="publication-meta">Journal of Software, 2026.</p>
        <p class="publication-links"><a href="https://doi.org/10.13328/j.cnki.jos.007435">Paper</a></p>
      </div>
    </article>

    <article class="publication-entry" data-publication-entry data-publication-direction="knowledge" aria-labelledby="publication-pir-title">
      <a class="publication-figure" href="https://arxiv.org/abs/2602.14451" aria-label="Open paper: Precedent-Informed Reasoning">
        <img src="{{ base_path }}/images/publications/pir.jpg" alt="Method diagram for test-time precedent-informed reasoning" loading="lazy">
      </a>
      <div class="publication-details">
        <h3 id="publication-pir-title"><a href="https://arxiv.org/abs/2602.14451">Precedent-Informed Reasoning: Mitigating Overthinking in Large Reasoning Models via Test-Time Precedent Learning</a></h3>
        <p><strong>Qianyue Wang</strong>, Jinwu Hu, Huanxiang Lin, Bolin Chen, Zhiquan Wen, Yaofo Chen, Yu Rong, Mingkui Tan.</p>
        <p class="publication-meta">arXiv preprint, 2026.</p>
        <p class="publication-links"><a href="https://arxiv.org/abs/2602.14451">Paper</a></p>
      </div>
    </article>

    <article class="publication-entry" data-publication-entry data-publication-direction="generation" aria-labelledby="publication-evidfuse-title">
      <a class="publication-figure" href="https://arxiv.org/abs/2601.05487" aria-label="Open paper: EvidFuse">
        <img src="{{ base_path }}/images/publications/evidfuse.jpg" alt="Method diagram for writing-time evidence construction in text-chart reports" loading="lazy">
      </a>
      <div class="publication-details">
        <h3 id="publication-evidfuse-title"><a href="https://arxiv.org/abs/2601.05487">EvidFuse: Writing-Time Evidence Learning for Consistent Text-Chart Data Reporting</a></h3>
        <p>Huanxiang Lin, <strong>Qianyue Wang</strong>, Jinwu Hu, Bailin Chen, Qing Du, Mingkui Tan.</p>
        <p class="publication-meta">arXiv preprint, 2026. Under review at TKDE.</p>
        <p class="publication-links"><a href="https://arxiv.org/abs/2601.05487">Paper</a></p>
      </div>
    </article>

    <article class="publication-entry" data-publication-entry data-publication-direction="generation" aria-labelledby="publication-dome-title">
      <a class="publication-figure" href="https://aclanthology.org/2025.naacl-long.63" aria-label="Open paper: Generating Long-form Story Using Dynamic Hierarchical Outlining">
        <img src="{{ base_path }}/images/publications/dome.jpg" alt="Method diagram for dynamic outlining and memory-enhanced long-form story generation" loading="lazy">
      </a>
      <div class="publication-details">
        <h3 id="publication-dome-title"><a href="https://aclanthology.org/2025.naacl-long.63">Generating Long-form Story Using Dynamic Hierarchical Outlining with Memory-Enhancement</a></h3>
        <p><strong>Qianyue Wang</strong>, Jinwu Hu, Zhengping Li, Yufeng Wang, Daiyuan Li, Yu Hu, Mingkui Tan.</p>
        <p class="publication-meta">NAACL, 2025.</p>
        <p class="publication-links">
          <a href="https://aclanthology.org/2025.naacl-long.63">Paper</a>
          <a href="https://github.com/Qianyue-Wang/Generating-Long-form-Story-Using-Dynamic-Hierarchical-Outlining-with-Memory-Enhancement">Code</a>
        </p>
      </div>
    </article>
  </div>
</div>
<script src="{{ base_path }}/assets/js/publication-filter.js" defer></script>

## 🏆 Award
- National Scholarship for Graduate Students, 2026.
- National Scholarship for Graduate Students, 2025.
- Tencent Scholarship, Grand Prize, 2025.
- Excellent Service Award, Chinese Society of Image and Graphics, 2024.
- Second Prize in The 19th "Challenge Cup" National College Students' Extracurricular Academic and Technological Works Competition, 2024.
- Excellent Undergraduate's Dissertation Award, 2024.
- National Scholarship for Undergraduate Students, 2023.


## 📘 Grants
- Guangdong Provincial College Student Innovation Project, Project Participant, 2022-2023.

## 💻 Internships

<img src="assets/images/china-southern-power-grid.png" alt="" style="display:block; width:150px; max-width:100%; height:auto; margin-bottom:0.5em;">

**Research Intern**, China Southern Power Grid Technology Co., Ltd.  
Guangzhou, China · Jul 2026–Aug 2026
- Designed and implemented LLM-based agents for automated large-scale power grid adjustment.
- Explored the reuse of prior experience and developed regional power balance recommendation algorithms to reduce reliance on empirical judgment in power system planning.

<img src="assets/images/pazhou-lab.png" alt="" width="40" height="40" style="display:block; margin-top:1.2em; margin-bottom:0.5em;">

**Research Intern**, Pazhou Laboratory  
Guangzhou, China · Jun 2025–Present
- Conduct research on human–LLM collaboration methods.
- Built an in-house website to demonstrate a novel interaction paradigm and led related qualitative and quantitative experiments.

## 🤝 Industry Collaboration

<img src="assets/images/china-southern-power-grid.png" alt="" style="display:block; width:150px; max-width:100%; height:auto; margin-bottom:0.5em;">

**Core Member**, Industry Collaboration with China Southern Power Grid  
Oct 2025–Oct 2028

- Contribute to an industry collaboration on AI-based main grid planning and decision support.
- Designed a data-driven analytical report writing system that links planning results, conclusions, and report content to support traceability and targeted revisions.

## 🎓 Professional Activities
- ICLR 2027, Reviewer.
- IEEE BIBM 2024, Reviewer.
- CSIG student member, 2024.
