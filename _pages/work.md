---
layout: page
title: work
permalink: /work/
nav: true
nav_order: 2
description: Clinical metagenomics, pathogen genomics, human variant analysis and research projects, each with the methods, diagrams and results behind it.
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url | bust_file_cache }}">

<p class="pf-lead">I build, validate and run the analyses behind clinical decisions, and I use the same toolkit to ask research questions. Each card below opens a case study with the problem, my approach, diagrams of the pipeline and the results.</p>

<p class="pf-kicker">Clinical metagenomics benchmarks, against characterised reference sets</p>
<div class="pf-tiles" style="margin-top: 0.5rem">
  <div class="pf-tile">
    <p class="pf-tile-label">Viral</p>
    <p class="pf-tile-value">100%</p>
    <p class="pf-tile-note">Accuracy</p>
  </div>
  <div class="pf-tile">
    <p class="pf-tile-label">Bacterial (16S rRNA)</p>
    <p class="pf-tile-value">92%</p>
    <p class="pf-tile-note">Sensitivity and specificity</p>
  </div>
  <div class="pf-tile">
    <p class="pf-tile-label">Parasitic</p>
    <p class="pf-tile-value">90%</p>
    <p class="pf-tile-note">Accuracy</p>
  </div>
  <div class="pf-tile">
    <p class="pf-tile-label">Fungal (ITS)</p>
    <p class="pf-tile-value">85%</p>
    <p class="pf-tile-note">Accuracy</p>
  </div>
</div>

{% assign clinical = site.projects | where: "category", "clinical" | sort: "importance" %}
{% assign research = site.projects | where: "category", "research" | sort: "importance" %}

<div class="pf-section" id="clinical">
<span class="pf-kicker">Anderson Diagnostics and Labs &middot; 2026 &ndash; present</span>
<h2>Clinical and public-health genomics</h2>
<div class="pf-grid pf-grid-2">
{% for p in clinical %}
  <a class="pf-card" href="{{ p.url | relative_url }}">
    <span class="pf-icon"><i class="{{ p.icon }}"></i></span>
    <h3>{{ p.title }}</h3>
    <p>{{ p.description }}</p>
    <ul class="pf-chips">{% for t in p.tags %}<li>{{ t }}</li>{% endfor %}</ul>
    <span class="pf-more">Read the case study &rarr;</span>
  </a>
{% endfor %}
</div>
</div>

<div class="pf-section" id="research">
<span class="pf-kicker">SRM-DBT Platform and M.Sc. research &middot; 2024 &ndash; 2025</span>
<h2>Research</h2>
<div class="pf-grid pf-grid-2">
{% for p in research %}
  <a class="pf-card" href="{{ p.url | relative_url }}">
    <span class="pf-icon"><i class="{{ p.icon }}"></i></span>
    <h3>{{ p.title }}</h3>
    <p>{{ p.description }}</p>
    <ul class="pf-chips">{% for t in p.tags %}<li>{{ t }}</li>{% endfor %}</ul>
    <span class="pf-more">Read the case study &rarr;</span>
  </a>
{% endfor %}
</div>
</div>

<div class="pf-section" id="code">
<span class="pf-kicker">Open source</span>
<h2>Code on GitHub</h2>
<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-brands fa-github"></i></span>
    <h3>Moh_MTB</h3>
    <p>Whole-genome TB drug-resistance pipeline in Nextflow. Grades 17 drugs against the WHO 2023 mutation catalogue and writes a clinical report for each sample.</p>
    <div class="pf-repo-meta"><span><i class="fa-solid fa-code"></i> Python, Nextflow</span><span><i class="fa-solid fa-scale-balanced"></i> MIT licence</span></div>
    <p class="pf-small"><a href="{{ '/projects/tb-wgs-pipeline/' | relative_url }}">Case study</a> &middot; <a href="https://github.com/muddassirbioinformatics/Moh_MTB">Repository</a></p>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-brands fa-github"></i></span>
    <h3>Moh_Vir</h3>
    <p>Human virus detection for paired-end NGS data: host depletion, viral mapping, de novo assembly and strain-level typing. A local port of ezVIR2 (University of Geneva).</p>
    <div class="pf-repo-meta"><span><i class="fa-solid fa-code"></i> Shell, R, Python</span><span><i class="fa-solid fa-scale-balanced"></i> GPL-3.0 licence</span></div>
    <p class="pf-small"><a href="{{ '/projects/viral-metagenomics/' | relative_url }}">Case study</a> &middot; <a href="https://github.com/muddassirbioinformatics/Moh_Vir">Repository</a></p>
  </div>
</div>
</div>

<div class="pf-section" id="toolbox">
<span class="pf-kicker">Skills</span>
<h2>The tools behind this work</h2>
<p>Each case study above names the stack it used. For the full list, grouped by what it is for and cross-referenced to the project it was used on, see the <a href="{{ '/skills/' | relative_url }}">skills page</a>.</p>
</div>

<div class="pf-section" id="also">
<span class="pf-kicker">Also</span>
<h2>Other work</h2>
<ul>
  <li><strong>Plant plastome assembly and phylogenomics</strong>: assembled chloroplast genomes and placed them in a phylogenomic context (Anderson Diagnostics and Labs).</li>
  <li><strong>Clinical RNA-Seq diagnostics</strong>: analysed clinical RNA-Seq samples and developed a screening assay for infertility evaluation (see the <a href="{{ '/projects/clinical-metagenomics/' | relative_url }}">clinical metagenomics case study</a>).</li>
  <li><strong>Medical coding</strong> (Episource, 2021&ndash;22): high-volume coding of patient records under HIPAA, with an Emerging Employee Award.</li>
</ul>
</div>
