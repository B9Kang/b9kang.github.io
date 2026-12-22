---
layout: research-home
title: Home
permalink: /
---

<div class="research-home">
  <section aria-labelledby="home-heading">
    <h1 id="home-heading">Beomgu Kang</h1>
    <div class="intro-grid">
      <div class="intro-text">
        <p>I’m a postdoctoral researcher in the Department of Artificial Intelligence at Korea University, advised by <a href="https://impel.korea.ac.kr/members/principal-investigator">Hyunseok Seo</a>. I study how AI systems can decide what information to collect and what to keep.</p>
        <p>During my Ph.D. at KAIST, I developed <strong>physics-informed learning</strong> methods for quantitative MRI. I used the Bloch equations to <strong>optimize acquisition protocols</strong> and tested them on MRI scanners. The protocols shortened scan times while preserving the accuracy of tissue property estimates.</p>
        <p>As a postdoc, I moved from designing fixed protocols to <strong>active sensing</strong>. My models choose what to measure next based on the task and what they’ve already observed. I also study how large language models can save memory by discarding entries from the <strong>KV cache</strong> without degrading the quality of their answers.</p>
        <p>In both settings, I work backward from an acceptable risk of error. <mark class="research-question">How many measurements or how much memory does a model need to perform reliably?</mark></p>
      </div>
      <div class="portrait-frame"><img class="research-portrait" src="{{ '/assets/img/beomgu-kang.jpg' | relative_url | append: '?v=3' }}" alt="Beomgu Kang" width="400" height="560"></div>
    </div>
    <ul class="profile-links" aria-label="Profile links">
      <li><a href="mailto:{{ site.data.socials.email }}">Email</a></li>
      <li><a href="https://github.com/{{ site.data.socials.github_username }}">GitHub</a></li>
      <li><a href="{{ '/assets/pdf/CV_BeomguKang.pdf' | relative_url }}" aria-label="CV (PDF)">CV</a></li>
    </ul>
  </section>

  <section aria-labelledby="news-heading">
    <h2 id="news-heading">News</h2>
    <ul class="research-news">
      <li><time datetime="2026-09">Sep 2026</time><span><a href="https://neurips.cc/virtual/2026/loc/sydney/poster/150282">Sparse Support Grounding for Heterogeneous MIL</a> was accepted at <strong>NeurIPS</strong> 2026.</span></li>
      <li><time datetime="2026-05">May 2026</time><span><a href="https://openreview.net/forum?id=8mkX2WU0hC">Robust MRI Protocol Optimization</a> was accepted at the <strong>ICML 2026 Workshop on AI4Physics</strong>.</span></li>
      <li><time datetime="2026-02">Feb 2026</time><span><a href="https://doi.org/10.1088/1361-6560/ae4285">Physics-Informed Optimization of Saturation-Transfer MRI Protocols</a> was accepted for publication in <strong>Physics in Medicine &amp; Biology (PMB)</strong>.</span></li>
      <li><time datetime="2026-01">Jan 2026</time><span><a href="https://openreview.net/pdf/d65069ded160e53c7d338ff8320d2f428f71f85b.pdf">Active Probabilistic Subsampling</a> was accepted at <strong>ICLR</strong> 2026. <a href="https://github.com/B9Kang/PGADPS">Code</a></span></li>
      <li><time datetime="2025-05">May 2025</time><span>Selected as an <a href="https://www.ismrm.org/25m/junior-fellows/">ISMRM Junior Fellow</a>.</span></li>
    </ul>
  </section>

  <section aria-labelledby="selected-heading">
    <div class="research-section-heading">
      <h2 id="selected-heading">Selected publications</h2>
      <a href="{{ '/publications/' | relative_url }}">All publications</a>
    </div>
    <div class="publications selected-publications">
      {% bibliography --group_by none --query @*[selected=true] %}
    </div>
  </section>
</div>
<script src="{{ '/assets/js/selected-paper-links.js' | relative_url | append: '?v=external-2026-papers' }}" defer></script>
