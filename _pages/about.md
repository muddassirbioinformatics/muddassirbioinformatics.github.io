---
layout: about
title: about
permalink: /
description: Bioinformatician and microbiologist in Chennai, India. Clinical metagenomics, pathogen genomics and transcriptomics. Open to PhD positions and R&D roles.
subtitle: Junior Bioinformatician, Anderson Diagnostics and Labs &middot; Microbiologist by training

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p>Chennai, India</p>
    <p>Two-time University Gold Medalist</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # highlights are written below with month-level dates instead

latest_posts:
  enabled: false
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url | bust_file_cache }}">

<p class="pf-lead">
I am a <strong>bioinformatician with wet-lab hands</strong>. I trained as a microbiologist at the bench, culturing, staining and testing clinical and food samples, and today I build and validate the computational pipelines that turn sequencing data into clinical answers.
</p>

I have always wanted to know _how things work_, and nothing is more intricately put together than the human body and the microbes that live with it. That curiosity took me from zoology to microbiology, out of a job in medical coding and back into research, and now into clinical genomics, where I work on **metagenomics, pathogen whole-genome sequencing, human variant analysis and transcriptomics**.

<span class="pf-status"><span class="pf-dot" aria-hidden="true"></span><span>Open to <strong>PhD positions</strong> and <strong>bioinformatics / R&amp;D roles</strong> in genomics</span></span>

<div class="pf-tiles pf-clear" role="list">
  <div class="pf-tile" role="listitem">
    <p class="pf-tile-label">University gold medals</p>
    <p class="pf-tile-value">2</p>
    <p class="pf-tile-note">M.Sc. Microbiology (2024) and PG Diploma, SRM (2025)</p>
  </div>
  <div class="pf-tile" role="listitem">
    <p class="pf-tile-label">Pathogen groups in my validated clinical pipelines</p>
    <p class="pf-tile-value">4</p>
    <p class="pf-tile-note">Viral, bacterial, parasitic and fungal</p>
  </div>
  <div class="pf-tile" role="listitem">
    <p class="pf-tile-label">TB drugs graded by my open-source WGS pipeline</p>
    <p class="pf-tile-value">17</p>
    <p class="pf-tile-note">Against the WHO 2023 mutation catalogue</p>
  </div>
  <div class="pf-tile" role="listitem">
    <p class="pf-tile-label">Manuscripts in the pipeline</p>
    <p class="pf-tile-value">4</p>
    <p class="pf-tile-note">Three under peer review, one in preparation (co-author)</p>
  </div>
</div>

<div class="pf-section" id="explore">
<span class="pf-kicker">Explore</span>
<h2>Three ways to get to know me</h2>
<div class="pf-grid">
  <a class="pf-card" href="{{ '/story/' | relative_url }}">
    <span class="pf-icon"><i class="fa-solid fa-route"></i></span>
    <h3>My story</h3>
    <p>Who I am: the curiosity that drives me, the career pivot I chose, and how I work, with evidence for each trait.</p>
    <span class="pf-more">Read my story &rarr;</span>
  </a>
  <a class="pf-card" href="{{ '/work/' | relative_url }}">
    <span class="pf-icon"><i class="fa-solid fa-dna"></i></span>
    <h3>My work</h3>
    <p>Clinical metagenomics, a TB drug-resistance pipeline, outbreak genomics, human variant calling and my research projects, with diagrams.</p>
    <span class="pf-more">See the work &rarr;</span>
  </a>
  <a class="pf-card" href="{{ '/vision/' | relative_url }}">
    <span class="pf-icon"><i class="fa-solid fa-compass"></i></span>
    <h3>My vision</h3>
    <p>Where I am heading: the questions I want to answer in host&ndash;microbiome biology and the roles where I can contribute most.</p>
    <span class="pf-more">See my goals &rarr;</span>
  </a>
</div>
<p class="pf-small pf-muted">Also: my <a href="{{ '/skills/' | relative_url }}">skills</a>, the <a href="{{ '/lab/' | relative_url }}">lab bench</a> with photographs from my microbiology training, my <a href="{{ '/publications/' | relative_url }}">publications</a> and my <a href="{{ '/cv/' | relative_url }}">CV</a>.</p>
</div>

<div class="pf-section" id="work">
<span class="pf-kicker">What I do</span>
<h2>From the sample to the answer</h2>
<p>I am comfortable along the whole path a clinical sample takes, and that is the thread through everything on this site.</p>
<div class="pf-flow" aria-label="From sample to clinical answer">
  <div class="pf-flow-step"><i class="fa-solid fa-flask-vial"></i><strong>Bench</strong><span>Culture, staining, AST, nucleic-acid extraction, RT-qPCR</span></div>
  <div class="pf-flow-arrow" aria-hidden="true"><i class="fa-solid fa-chevron-right"></i></div>
  <div class="pf-flow-step"><i class="fa-solid fa-dna"></i><strong>Sequencing data</strong><span>Short-read and long-read FASTQ, quality control</span></div>
  <div class="pf-flow-arrow" aria-hidden="true"><i class="fa-solid fa-chevron-right"></i></div>
  <div class="pf-flow-step"><i class="fa-solid fa-diagram-project"></i><strong>Pipelines</strong><span>Nextflow, Docker, Linux; validated against reference sets</span></div>
  <div class="pf-flow-arrow" aria-hidden="true"><i class="fa-solid fa-chevron-right"></i></div>
  <div class="pf-flow-step"><i class="fa-solid fa-file-waveform"></i><strong>Answer</strong><span>Clinical report, outbreak insight or biological hypothesis</span></div>
</div>
</div>

<div class="pf-section" id="highlights">
<span class="pf-kicker">Highlights</span>
<h2>Recent milestones</h2>
<ul class="pf-timeline">
  <li class="pf-tl-item pf-tl-research">
    <div class="pf-tl-content">
      <div class="pf-tl-when">Nov 2026</div>
    <p class="pf-tl-title">Released two open-source pipelines on GitHub</p>
    <p class="pf-tl-text"><a href="{{ '/projects/tb-wgs-pipeline/' | relative_url }}">Moh_MTB</a> (TB drug resistance from whole genomes) and <a href="{{ '/projects/viral-metagenomics/' | relative_url }}">Moh_Vir</a> (human virus detection from NGS data).</p>
    </div>
  </li>
  <li class="pf-tl-item pf-tl-work">
    <div class="pf-tl-content">
      <div class="pf-tl-when">Feb 2026</div>
    <p class="pf-tl-title">Joined Anderson Diagnostics and Labs as Junior Bioinformatician</p>
    <p class="pf-tl-text">Clinical metagenomics, pathogen genomics, human germline variant analysis and outbreak investigation.</p>
    </div>
  </li>
  <li class="pf-tl-item pf-tl-award">
    <div class="pf-tl-content">
      <div class="pf-tl-when">2025&ndash;26</div>
    <p class="pf-tl-title">Watson Impact Scholarship for Excellence (Biotecnika)</p>
    </div>
  </li>
  <li class="pf-tl-item pf-tl-edu">
    <div class="pf-tl-content">
      <div class="pf-tl-when">Jul 2025</div>
    <p class="pf-tl-title">PG Diploma in Advanced Life Science Technology, University Gold Medal</p>
    <p class="pf-tl-text">SRM Institute of Science and Technology. Dissertation on <a href="{{ '/projects/hibernation-lncrna/' | relative_url }}">long non-coding RNAs in hibernating muscle</a>.</p>
    </div>
  </li>
  <li class="pf-tl-item pf-tl-edu">
    <div class="pf-tl-content">
      <div class="pf-tl-when">May 2024</div>
    <p class="pf-tl-title">M.Sc. Microbiology, University Gold Medal</p>
    <p class="pf-tl-text">Bharath Institute of Science and Technology, Chennai (CGPA 9.11/10).</p>
    </div>
  </li>
</ul>
</div>

<div class="pf-section">
<span class="pf-kicker">Get in touch</span>
<h2>Let's talk</h2>
<p>If you are recruiting PhD students in <strong>host&ndash;microbiome interaction, regulatory genomics or infectious-disease genomics</strong>, or you need a bioinformatician who understands the wet lab, I would be glad to hear from you. You can download my <a href="{{ '/assets/pdf/Mohammed_Muddassir_Iqbal_Academic_CV.pdf' | relative_url }}">academic CV</a> or my <a href="{{ '/assets/pdf/Mohammed_Muddassir_Iqbal_Resume.pdf' | relative_url }}">industry résumé</a>.</p>
</div>
