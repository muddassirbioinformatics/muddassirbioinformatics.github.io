---
layout: page
title: skills
permalink: /skills/
nav: true
nav_order: 3
description: What I can do, grouped by what it is for, and the project each stack was actually used on.
toc:
  sidebar: left
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url | bust_file_cache }}">

<p class="pf-lead">A skill list is only worth reading if you can see where it was used. Below is what I work with, grouped by purpose, followed by the exact stack behind each project on this site.</p>

<div class="pf-callout">
<h4><i class="fa-solid fa-circle-info"></i> How to read this</h4>
<p>Everything here has been used on real data, either in a diagnostics laboratory, in a dissertation or in a pipeline I have released. Nothing is listed because I have read about it, and there are no self-rated percentage bars, because they mean nothing to a reviewer.</p>
</div>

<div class="pf-section" id="computational">
<span class="pf-kicker">Domain 1</span>
<h2>Workflows and engineering</h2>
<p>Making an analysis something that another person can run next year and get the same answer.</p>
<ul class="pf-chips">
  <li>Linux</li><li>Bash / shell scripting</li><li>Nextflow</li><li>Docker</li><li>conda</li><li>Python</li><li>R</li><li>Git and GitHub</li><li>Version pinning and reproducibility</li><li>Benchmarking against reference sets</li><li>Web-based reporting portals</li><li>Clinical report generation</li><li>AI-assisted development and troubleshooting</li>
</ul>
</div>

<div class="pf-section" id="microbial">
<span class="pf-kicker">Domain 2</span>
<h2>Microbial genomics and metagenomics</h2>
<p>Working out what organisms are present, and what the dangerous ones can do.</p>
<ul class="pf-chips">
  <li>16S rRNA metataxonomics (species level)</li><li>ITS metataxonomics</li><li>Short-read and long-read amplicon data</li><li>Shotgun metagenomics</li><li>Viral metagenomics</li><li>Parasite metagenomics</li><li>Host depletion</li><li>Bacterial whole-genome sequencing</li><li><em>M. tuberculosis</em> lineage and spoligotyping</li><li>Genotypic drug-resistance prediction</li><li>WHO 2023 mutation catalogue</li><li>Core-genome MLST (cgMLST)</li><li>cgLIN code assignment</li><li>AMR gene detection and resistome profiling</li><li>Mixed-infection detection</li><li>Transmission relatedness and SNP distances</li><li>De novo assembly</li><li>Plastome assembly</li><li>Phylogenomics</li>
</ul>
</div>

<div class="pf-section" id="human">
<span class="pf-kicker">Domain 3</span>
<h2>Human genomics and transcriptomics</h2>
<p>Reading the host side: variants in a genome, and which transcripts respond to a condition.</p>
<ul class="pf-chips">
  <li>GATK Best Practices germline workflow</li><li>FASTQ &rarr; BAM &rarr; VCF</li><li>Duplicate marking</li><li>Base quality score recalibration</li><li>HaplotypeCaller</li><li>VCF filtering</li><li>Functional annotation and variant prioritisation</li><li>RNA-Seq</li><li>Differential gene expression</li><li>Transcript assembly</li><li>lncRNA discovery and classification</li><li>Coding-potential filtering</li><li>Target-gene prediction (cis, antisense, same-strand)</li><li>Alignment and coverage QC</li>
</ul>
</div>

<div class="pf-section" id="wetlab">
<span class="pf-kicker">Domain 4</span>
<h2>Wet lab and diagnostics</h2>
<p>The work that produces the data in the first place. <a href="{{ '/lab/' | relative_url }}">Photographs from my training are on the lab bench page.</a></p>
<ul class="pf-chips">
  <li>DNA / RNA extraction (silica spin column)</li><li>Benchtop centrifugation (RCF, rotor balancing)</li><li>NanoDrop quantification and purity QC (A260/A280, A260/A230)</li><li>PCR</li><li>RT-qPCR with SYBR Green</li><li>Melt-curve analysis</li><li>Primer design and optimisation</li><li>Sanger sequencing preparation</li><li>Gel electrophoresis</li><li>SDS-PAGE</li><li>Protein isolation</li><li>Cryostat handling</li><li>Culture and streaking</li><li>Gram staining and microscopy</li><li>Biochemical identification (TSI, urease, citrate, indole, catalase, oxidase, coagulase)</li><li>Antibiotic susceptibility testing</li><li>Minimum inhibitory concentration</li><li>Checkerboard and synergy assays</li><li>Green synthesis of nanoparticles</li><li>UV&ndash;Vis spectrophotometry</li><li>KOH mount and lactophenol cotton blue</li><li>Media preparation and autoclaving</li><li>Food microbiology: detection, enumeration, MPN</li><li>ISO, IS, APHA and HACCP methods</li><li>NABL quality practice</li>
</ul>
</div>

<div class="pf-section" id="stacks">
<span class="pf-kicker">Evidence</span>
<h2>The stack behind each project</h2>
<p>The same information from the other direction: which tools actually went into which piece of work.</p>

<div class="pf-table-wrap">
<table class="pf-table">
<thead><tr><th>Project</th><th>Tools and methods used</th></tr></thead>
<tbody>
<tr>
  <td><a href="{{ '/projects/clinical-metagenomics/' | relative_url }}"><strong>Clinical metagenomics platform</strong></a><br><span class="pf-small pf-muted">Anderson Diagnostics</span></td>
  <td>Nextflow, Docker, Linux, 16S rRNA and ITS metataxonomics, shotgun metagenomics, host depletion, taxonomic profiling, benchmarking against reference sets, clinical database design, web reporting portal</td>
</tr>
<tr>
  <td><a href="{{ '/projects/tb-wgs-pipeline/' | relative_url }}"><strong>Moh_MTB &mdash; TB drug resistance</strong></a><br><span class="pf-small pf-muted">Open source</span></td>
  <td>Nextflow, Docker, Python, fastp, Mykrobe, Sylph, Kraken2, BWA-MEM, SAMtools, mosdepth, bcftools, LoFreq, freebayes, shovill, minimap2, bcftools csq, SnpEff, TB-Profiler, WHO 2023 catalogue, MultiQC, snp-dists, IQ-TREE</td>
</tr>
<tr>
  <td><a href="{{ '/projects/typhi-outbreak/' | relative_url }}"><strong><em>S.</em> Typhi outbreak genomics</strong></a><br><span class="pf-small pf-muted">Anderson Diagnostics</span></td>
  <td>Read QC, genome assembly, GenoTyphi genotyping, core-genome MLST, cgLIN code assignment, AMR gene profiling, transmission inference</td>
</tr>
<tr>
  <td><a href="{{ '/projects/human-variants/' | relative_url }}"><strong>Human germline variant analysis</strong></a><br><span class="pf-small pf-muted">Anderson Diagnostics</span></td>
  <td>fastp, BWA-MEM, duplicate marking, GATK BQSR, GATK HaplotypeCaller, VCF filtering, functional annotation, variant prioritisation</td>
</tr>
<tr>
  <td><a href="{{ '/projects/viral-metagenomics/' | relative_url }}"><strong>Moh_Vir &mdash; virus detection</strong></a><br><span class="pf-small pf-muted">Open source</span></td>
  <td>Shell, Python, R, conda, fastp, SNAP (hg38, UniVec, viral RefSeq), tagdust2, MEGAHIT, metaSPAdes, NCBI Entrez strain typing, coverage reporting</td>
</tr>
<tr>
  <td><a href="{{ '/projects/hibernation-lncrna/' | relative_url }}"><strong>lncRNAs in hibernating muscle</strong></a><br><span class="pf-small pf-muted">PG Diploma dissertation</span></td>
  <td>SRA Toolkit, FastQC, HISAT2, SAMtools, Qualimap, StringTie, gffread, FEELnc, CPC2, custom Python, GffCompare, featureCounts, edgeR, BEDTools</td>
</tr>
<tr>
  <td><a href="{{ '/projects/mrsa-synergy/' | relative_url }}"><strong>MRSA synergy study</strong></a><br><span class="pf-small pf-muted">M.Sc. dissertation</span></td>
  <td>Clinical isolate handling, green synthesis of silver nanoparticles, UV&ndash;Vis spectrophotometry, agar well diffusion, minimum inhibitory concentration, 96-well plate reader, synergy testing, conjugation</td>
</tr>
</tbody>
</table>
</div>
</div>

<div class="pf-section" id="certs">
<span class="pf-kicker">Formal training</span>
<h2>Certifications</h2>
<div class="pf-grid">
  <div class="pf-card"><h4>Next-Generation Sequencing</h4><p class="pf-small pf-muted">2025</p></div>
  <div class="pf-card"><h4>Cell Culture Technology</h4><p class="pf-small pf-muted">NPTEL, 2023</p></div>
  <div class="pf-card"><h4>Medical Laboratory Technology</h4><p class="pf-small pf-muted">Diploma, 2019</p></div>
  <div class="pf-card"><h4>Computer Applications</h4><p class="pf-small pf-muted">Honorary diploma, 2013</p></div>
</div>
</div>

<div class="pf-section">
<span class="pf-kicker">Languages</span>
<h2>Languages I speak</h2>
<ul class="pf-chips">
  <li>Urdu &mdash; mother tongue</li><li>Tamil &mdash; native</li><li>English &mdash; professional working proficiency</li>
</ul>
</div>

<p class="pf-small"><a href="{{ '/work/' | relative_url }}">See the projects these were used on &rarr;</a> &middot; <a href="{{ '/cv/' | relative_url }}">Full CV &rarr;</a></p>
