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
<h2>Toolbox</h2>
<p>Grouped the way I use them. The case studies show which tools went into which project.</p>
<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <h4><i class="fa-solid fa-gears"></i> Workflows and engineering</h4>
    <ul class="pf-chips"><li>Linux / Bash</li><li>Nextflow</li><li>Docker</li><li>conda</li><li>Python</li><li>R</li><li>Git and GitHub</li><li>Web reporting portals</li><li>AI-assisted development</li></ul>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-bacteria"></i> Microbial genomics and metagenomics</h4>
    <ul class="pf-chips"><li>16S rRNA metataxonomics</li><li>ITS metataxonomics</li><li>Short and long reads</li><li>Shotgun metagenomics</li><li>Viral and parasite metagenomics</li><li>Bacterial WGS</li><li>TB lineage and drug resistance</li><li>cgMLST and cgLIN</li><li>AMR gene detection</li><li>Plastome assembly and phylogenomics</li></ul>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-dna"></i> Human genomics and transcriptomics</h4>
    <ul class="pf-chips"><li>GATK Best Practices</li><li>FASTQ &rarr; BAM &rarr; VCF</li><li>Variant filtering and annotation</li><li>RNA-Seq and DGE</li><li>lncRNA discovery</li><li>fastp</li><li>FastQC</li><li>Trimmomatic</li><li>BWA-MEM</li><li>SAMtools</li><li>HISAT2</li><li>StringTie</li><li>featureCounts</li><li>edgeR</li><li>FEELnc</li><li>CPC2</li><li>GffCompare</li><li>BEDTools</li><li>Qualimap</li></ul>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-flask"></i> Wet lab and diagnostics</h4>
    <ul class="pf-chips"><li>RT-qPCR and PCR</li><li>Primer design</li><li>Sanger sequencing</li><li>DNA/RNA extraction</li><li>NanoDrop QC</li><li>Gel electrophoresis</li><li>SDS-PAGE</li><li>Protein isolation</li><li>Cryostat handling</li><li>Culture and identification</li><li>Antibiotic susceptibility testing</li><li>MIC and checkerboard assays</li><li>Food microbiology (ISO, HACCP)</li></ul>
  </div>
</div>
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
