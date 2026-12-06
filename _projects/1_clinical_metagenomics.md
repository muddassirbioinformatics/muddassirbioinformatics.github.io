---
layout: page
title: Clinical metagenomics platform
permalink: /projects/clinical-metagenomics/
description: In-house pipelines that identify bacteria, fungi, viruses and parasites directly from patient samples, plus the web portal that turns a FASTQ file into a clinical report.
category: clinical
importance: 1
icon: fa-solid fa-microscope
tags: [16S rRNA, ITS, Shotgun, Nextflow, Docker, Clinical reporting]
mermaid:
  enabled: true
  zoomable: false
toc:
  sidebar: left
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url | bust_file_cache }}">

<p class="pf-lead">Culture finds what it is designed to grow. Sequencing everything in a sample finds what is actually there. I built and validated the in-house pipelines that let our laboratory do that for four groups of pathogens, and the portal that puts them in the hands of clinical staff.</p>

## The problem

A clinician sends a sample and needs to know what is in it. Culture takes days, misses organisms that will not grow, and says nothing about the rest of the microbial community. Metagenomic sequencing can answer the broader question, but only with a pipeline that is reproducible, validated against known material, and able to produce something a clinician can actually read.

<div class="pf-callout">
<h4><i class="fa-solid fa-circle-info"></i> My role</h4>
<p>I built the pipelines, benchmarked them against characterised reference sets, containerised them for reproducibility, and designed the web portal and clinical database around them. This is production work in a diagnostics laboratory, done with my team and shown here with my employer's permission; no patient data appear anywhere on this site.</p>
</div>

## Four assays, one platform

Different questions need different molecules sequenced. The platform covers four, across both short-read and long-read data.

<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-bacterium"></i></span>
    <h3>Bacteria &middot; 16S rRNA</h3>
    <p>Amplicon metataxonomics of the 16S ribosomal RNA gene. Long reads cover the full gene, which is what makes <strong>species-level</strong> assignment possible rather than genus-level.</p>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-spaghetti-monster-flying"></i></span>
    <h3>Fungi &middot; ITS</h3>
    <p>The internal transcribed spacer region is the fungal counterpart of 16S, and the standard barcode for identifying yeasts and moulds.</p>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-virus"></i></span>
    <h3>Viruses</h3>
    <p>Shotgun sequencing with host depletion, then reference-based detection. My <a href="{{ '/projects/viral-metagenomics/' | relative_url }}">Moh_Vir pipeline</a> handles this end to end.</p>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-worm"></i></span>
    <h3>Parasites</h3>
    <p>Shotgun metagenomics against eukaryotic references, for organisms that routine microscopy can easily miss.</p>
  </div>
</div>

## How a sample becomes a report

```mermaid
flowchart TD
    A["Patient sample"] --> B["DNA / RNA extraction<br/>and QC"]
    B --> C["Sequencing<br/>short-read or long-read"]
    C --> D["Read QC and trimming"]
    D --> E{"Which assay?"}
    E -->|16S rRNA| F["Bacterial metataxonomics<br/>species level"]
    E -->|ITS| G["Fungal metataxonomics"]
    E -->|Shotgun| H["Host depletion"]
    H --> I["Viral detection"]
    H --> J["Parasite detection"]
    F --> K["Taxonomic profile<br/>and abundance table"]
    G --> K
    I --> K
    J --> K
    K --> L["Interpretation against<br/>the clinical database"]
    L --> M["Clinical diagnostic report"]
```

Every stage runs inside a container, and the whole thing is orchestrated in Nextflow, so a run can be repeated months later and give the same answer.

## Validation: the numbers that let us trust it

A pipeline is only as good as the reference material it has been tested against. I benchmarked each assay against characterised reference sets before it was used.

<ul class="pf-meters" role="list">
  <li class="pf-meter">
    <span class="pf-meter-name">Viral<small>Accuracy</small></span>
    <span class="pf-meter-track"><span class="pf-meter-fill" style="width: 100%"></span></span>
    <span class="pf-meter-value">100%</span>
  </li>
  <li class="pf-meter">
    <span class="pf-meter-name">Bacterial, 16S rRNA<small>Sensitivity and specificity</small></span>
    <span class="pf-meter-track"><span class="pf-meter-fill" style="width: 92%"></span></span>
    <span class="pf-meter-value">92%</span>
  </li>
  <li class="pf-meter">
    <span class="pf-meter-name">Parasitic<small>Accuracy</small></span>
    <span class="pf-meter-track"><span class="pf-meter-fill" style="width: 90%"></span></span>
    <span class="pf-meter-value">90%</span>
  </li>
  <li class="pf-meter">
    <span class="pf-meter-name">Fungal, ITS<small>Accuracy</small></span>
    <span class="pf-meter-track"><span class="pf-meter-fill" style="width: 85%"></span></span>
    <span class="pf-meter-value">85%</span>
  </li>
</ul>
<p class="pf-note">Benchmarked against characterised reference sets. The fungal ITS assay is the weakest of the four, which is consistent with how variable ITS reference databases are between fungal genera; improving it is ongoing work.</p>

## The analysis portal

Pipelines that only their author can run do not help a laboratory. I built a web-based portal so that staff can run an analysis without touching the command line.

<ol class="pf-steps">
  <li><strong>Upload</strong>FASTQ files go in through the browser, with the sample sheet.</li>
  <li><strong>Run</strong>The portal launches the right Nextflow pipeline for the assay.</li>
  <li><strong>Track</strong>Progress and quality-control metrics are visible while it runs.</li>
  <li><strong>Report</strong>A formatted clinical diagnostic report comes out at the end.</li>
</ol>

## The clinical database behind it

I designed and curated a database for metataxonomic profiling in reproductive diagnostics, focused on the **endometrial microbiome**. The composition of that community is associated with implantation and fertility outcomes, so a reference set of profiles makes an individual patient's result interpretable rather than just a list of species. Alongside it I analysed clinical RNA-Seq samples and developed an RNA-Seq-based screening assay used in infertility evaluation.

## What I take from this project

<div class="pf-grid">
  <div class="pf-card"><h4>Reproducibility is a design choice</h4><p>Nextflow plus Docker, with pinned versions, is the difference between a result and a result you can defend.</p></div>
  <div class="pf-card"><h4>Validation comes before deployment</h4><p>Every assay here has a number attached to it, including the one that is not yet good enough.</p></div>
  <div class="pf-card"><h4>The last mile is the report</h4><p>A taxonomic table is not a diagnosis. Making the output readable is part of the engineering.</p></div>
</div>

<p class="pf-small"><a href="{{ '/work/' | relative_url }}">&larr; Back to all work</a></p>
