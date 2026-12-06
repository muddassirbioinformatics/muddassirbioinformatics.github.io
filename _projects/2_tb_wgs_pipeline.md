---
layout: page
title: TB drug resistance from whole genomes
permalink: /projects/tb-wgs-pipeline/
description: Moh_MTB, an open-source Nextflow pipeline that takes sequencing reads from a tuberculosis isolate and grades resistance to 17 drugs against the WHO 2023 catalogue.
category: clinical
importance: 2
icon: fa-solid fa-lungs
tags: [Nextflow, WHO 2023 catalogue, H37Rv, Lineage, AMR, Open source]
mermaid:
  enabled: true
  zoomable: false
toc:
  sidebar: left
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url | bust_file_cache }}">

<p class="pf-lead">Drug-susceptibility testing for tuberculosis by culture takes weeks, because the organism grows so slowly. The resistance is already written in the genome. <strong>Moh_MTB</strong> reads it: from paired-end FASTQ to a graded clinical report for 17 drugs.</p>

<p class="pf-chips" style="display:flex"><a class="pf-chip" href="https://github.com/muddassirbioinformatics/Moh_MTB"><i class="fa-brands fa-github"></i> github.com/muddassirbioinformatics/Moh_MTB</a> <span class="pf-chip">Nextflow + Docker</span> <span class="pf-chip">MIT licence</span></p>

<div class="pf-callout">
<h4><i class="fa-solid fa-triangle-exclamation"></i> Status: validation build</h4>
<p>Every report the pipeline produces carries the banner <strong>"VALIDATION BUILD &ndash; NOT FOR CLINICAL USE"</strong> until its own validation protocol is signed off, and all cut-offs in the configuration are marked provisional. I would rather ship an honest banner than an unverified clinical result.</p>
</div>

## Why this matters

India carries the largest share of the world's tuberculosis. Multidrug-resistant TB is treatable, but only if the resistance is known early enough to choose the right regimen. Whole-genome sequencing turns weeks of culture-based testing into a one-day analysis, and gives lineage and transmission information as a by-product.

## The pipeline

Fifteen steps, each one a module that writes its own summary and PDF so that a reviewer can see exactly where a call came from.

```mermaid
flowchart TD
    A["Paired-end FASTQ<br/>from a cultured isolate"] --> B["00 Input check<br/>files, naming, database integrity"]
    B --> C["01 Read QC<br/>fastp: trimming, yield, Q30"]
    C --> D["02 Species check<br/>Mykrobe, Sylph, Kraken2"]
    D --> E["03 Alignment to H37Rv<br/>BWA-MEM, samtools"]
    E --> F["04 Coverage<br/>mosdepth: depth, breadth, gene drop-out"]
    F --> G["05 Variant calling<br/>bcftools, LoFreq, freebayes"]
    G --> H["06 Deletion confirmation<br/>shovill, minimap2"]
    H --> I["07 Annotation<br/>bcftools csq, SnpEff"]
    I --> J["08 Lineage and spoligotype<br/>TB-Profiler"]
    J --> K["09 Resistance grading<br/>WHO 2023 catalogue, 17 drugs"]
    K --> L["10 Mixed-infection check"]
    L --> M["11 Classification<br/>Hr-TB / RR / MDR / pre-XDR / XDR"]
    M --> N["12 Clinical report"]
    N --> O["R1 Run QC and MultiQC"]
    O --> P["R2 Relatedness, on request<br/>SNP distances, IQ-TREE"]
```

### Design decisions worth explaining

<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <h4><i class="fa-solid fa-layer-group"></i> Three variant callers, not one</h4>
    <p>bcftools, LoFreq and freebayes are merged. LoFreq in particular catches <strong>minority variants</strong>, the sub-population of resistant bacteria that a single caller can miss and that matters clinically.</p>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-magnifying-glass-chart"></i> Two independent species checks</h4>
    <p>Non-tuberculous mycobacteria are easy to mistake for <em>M. tuberculosis</em>. Two methods must agree before the sample is treated as MTBC, and other organisms are screened out.</p>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-chart-area"></i> Assembly only where it is needed</h4>
    <p>A gene with no coverage might be deleted, or might just be a sequencing artefact. Step 06 assembles only the drop-out regions to confirm a true deletion, which keeps the pipeline fast.</p>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-lock"></i> Everything is pinned</h4>
    <p>Containers in <code>conf/containers.tsv</code>, database versions in <code>conf/resources.yaml</code>, all thresholds in <code>conf/thresholds.yaml</code>. A run can be reproduced exactly, and a fresh checkout is checked against bundled expected output.</p>
  </div>
</div>

## What comes out

For each sample the pipeline reports:

- **Resistance for 17 drugs**, graded against the WHO 2023 mutation catalogue (version 2), with the supporting mutation for each call.
- **A WHO category**: isoniazid-resistant, rifampicin-resistant, MDR, pre-XDR or XDR.
- **Lineage and spoligotype**, which place the isolate in its global context.
- **A mixed-infection flag**, when more than one strain appears to be present.
- **Optional relatedness**: SNP distances and a tree across a run, for suspected transmission clusters.
- Per-step PDFs with a plain-language page first, then the technical detail.

<details class="pf-details">
<summary>A note on how the WHO catalogue is applied</summary>
<p>The WHO catalogue grades mutations by confidence, from "associated with resistance" down to "not associated". The pipeline rebuilds its lookup tables from the published catalogue with <code>bin/build_who_tables.py</code> rather than hard-coding a mutation list, so that a catalogue update is a rebuild rather than a rewrite. Variants that are not in the catalogue are reported as variants of uncertain significance instead of being silently dropped, and <code>tools/export_variants.sh</code> can export every variant of every sample for review.</p>
</details>

## What I learned building it

<div class="pf-grid">
  <div class="pf-card"><h4>Clinical software needs a paper trail</h4><p>Each step writes its own summary and report, so any call can be traced back to the evidence behind it.</p></div>
  <div class="pf-card"><h4>Reference data are part of the software</h4><p>Pinning database versions matters as much as pinning tool versions; a catalogue change silently alters results otherwise.</p></div>
  <div class="pf-card"><h4>Say what is not validated</h4><p>The banner and the provisional-threshold markers are deliberate. Overstating readiness is the real risk in diagnostics.</p></div>
</div>

<p class="pf-small"><a href="{{ '/work/' | relative_url }}">&larr; Back to all work</a></p>
