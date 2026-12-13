---
layout: page
title: Human germline variant analysis
permalink: /projects/human-variants/
description: "Sentieon-based primary and secondary analysis from FASTQ to BAM/VCF, and the question I am now asking with the data it produces: does host genetic variation shape the microbiome?"
category: clinical
importance: 4
icon: fa-solid fa-dna
tags: [Sentieon, BWA-MEM, Quality recalibration, Variant calling]
mermaid:
  enabled: true
  zoomable: false
toc:
  sidebar: left
---

<p class="pf-lead">Finding the handful of meaningful differences between one person's genome and the reference is a well-trodden path, and that is exactly why it has to be walked carefully. As part of the primary and secondary analysis team, I run this workflow on Sentieon from raw reads to an analysis-ready BAM and VCF, which then goes to the tertiary analysis team for filtering, annotation and clinical interpretation.</p>

## The workflow

```mermaid
flowchart LR
    A["FASTQ<br/>short reads"] --> B["Read QC and trimming<br/>fastp"]
    B --> C["Alignment to the<br/>human reference<br/>BWA-MEM"]
    C --> D["Mark duplicates"]
    D --> E["Base quality score<br/>recalibration"]
    E --> F["Analysis-ready BAM"]
    F --> G["Variant calling<br/>Sentieon"]
    G --> H["VCF<br/>SNVs and indels"]
    H --> I["Handed to the<br/>tertiary analysis team"]
    I --> J["Filtering, annotation<br/>and interpretation"]
```

### Why each step earns its place

<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <h4><i class="fa-solid fa-broom"></i> Duplicate marking</h4>
    <p>PCR duplicates are copies of the same original fragment. Counted as independent observations they make a sequencing error look like a confident variant.</p>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-sliders"></i> Base quality score recalibration</h4>
    <p>Sequencers systematically over- or under-estimate their own confidence depending on context. BQSR corrects those patterns empirically, so the caller's probabilities mean what they say.</p>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-align-left"></i> Local reassembly in variant calling</h4>
    <p>Rather than reading each position independently, the caller reassembles active regions, which is what makes indels and clustered variants reliable.</p>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-people-arrows"></i> Handoff to tertiary analysis</h4>
    <p>A raw VCF holds millions of variants. Filtering removes the technical artefacts; annotation adds the gene, consequence and population frequency that turn a coordinate into a candidate. That interpretation step is run by the tertiary analysis team downstream of the BAM/VCF I produce.</p>
  </div>
</div>

## Where I am taking it: host genetics meets the microbiome

This is the thread that ties my clinical work to the research I want to do. Having both human variant calls and metagenomic profiles from clinical cohorts in the same laboratory is an unusual position to be in, and I am using it to investigate **associations between host genetic variation and microbiome composition**, looking for host-genomic correlates of dysbiosis.

<div class="pf-callout">
<h4><i class="fa-solid fa-lightbulb"></i> The question</h4>
<p>Two patients eat similarly and live similarly, yet one carries a disrupted microbial community and the other does not. How much of that difference is written in the host genome, in the genes that govern mucosal immunity, barrier function and nutrient availability? This is early-stage, exploratory work, and it is the question I most want to pursue in a PhD.</p>
</div>

<p class="pf-small"><a href="{{ '/vision/' | relative_url }}">Read more about where this is going &rarr;</a> &middot; <a href="{{ '/work/' | relative_url }}">&larr; Back to all work</a></p>
