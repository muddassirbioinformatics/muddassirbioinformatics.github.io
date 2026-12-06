---
layout: page
title: Moh_Vir, human virus detection
permalink: /projects/viral-metagenomics/
description: "An open-source pipeline that finds human viruses in sequencing data: host depletion, viral mapping, de novo assembly and strain-level typing."
category: clinical
importance: 5
icon: fa-solid fa-virus
tags: [Metagenomics, Host depletion, SNAP, MEGAHIT, metaSPAdes, Open source]
mermaid:
  enabled: true
  zoomable: false
toc:
  sidebar: left
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url | bust_file_cache }}">

<p class="pf-lead">In a clinical sample, the virus you are looking for might be one read in ten thousand; almost everything else is the patient. <strong>Moh_Vir</strong> strips away the human background, finds what virus is left, and then types it to the strain.</p>

<p class="pf-chips" style="display:flex"><a class="pf-chip" href="https://github.com/muddassirbioinformatics/Moh_Vir"><i class="fa-brands fa-github"></i> github.com/muddassirbioinformatics/Moh_Vir</a> <span class="pf-chip">Shell, R, Python</span> <span class="pf-chip">GPL-3.0 licence</span></p>

<div class="pf-callout">
<h4><i class="fa-solid fa-heart"></i> Credit where it is due</h4>
<p>Moh_Vir is my renamed, Ubuntu-local port of <strong>ezVIR2</strong> from the Zdobnov lab at the University of Geneva. The scientific design is theirs; my work was porting it to run reliably on local infrastructure, fixing the bugs that surfaced along the way, and documenting it so that someone else can set it up. If you use it, please cite <a href="https://dx.doi.org/10.1128%2FJCM.01389-14">Cordey <em>et al.</em>, <em>J Clin Microbiol</em>, 2015</a>, and see NOTICE.md in the repository.</p>
</div>

## The two-phase design

```mermaid
flowchart TD
    A["Paired-end FASTQ"] --> B["fastp<br/>quality trimming"]
    B --> C["SNAP vs hg38<br/>human host depletion"]
    C --> D["tagdust2<br/>low-complexity filtering"]
    D --> E["SNAP vs UniVec<br/>vector and adapter removal"]
    E --> F["Phase 1: SNAP vs viral RefSeq<br/>per-genome coverage"]
    F --> G["R report<br/>coverage %, depth, plots"]
    E --> H["MEGAHIT<br/>de novo assembly"]
    E --> I["metaSPAdes<br/>second assembler, low coverage"]
    G --> J["Phase 2: strain typing<br/>against the best hit's cluster"]
    J --> K["Per-strain coverage,<br/>depth and histograms"]
```

<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <h4><i class="fa-solid fa-eraser"></i> Why deplete the host first</h4>
    <p>Human reads can be well over 99% of a clinical sample. Removing them makes the viral search both faster and far more sensitive, because the remaining reads are not competing against the host genome for alignments.</p>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-code-branch"></i> Why two assemblers</h4>
    <p>MEGAHIT is fast and handles depth well; metaSPAdes does better at low coverage. Running both means a divergent or lightly covered virus has two chances of being reconstructed.</p>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-magnifying-glass-plus"></i> Why a second phase</h4>
    <p>Phase 1 says which virus. Phase 2 re-maps against the strains within that virus's cluster, which is what distinguishes one genotype from another, and that distinction can change prognosis and treatment.</p>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-ruler"></i> Interpretation rules, written down</h4>
    <p>The README states the thresholds: a high-confidence strain call needs coverage above 50% and depth above 100&times;, and near-identical coverage across several strains means reporting at species level only.</p>
  </div>
</div>

## A worked example

Run on public SRA data (accession `SRR33223221`), phase 1 found 16 viruses, with the top hit `NC_003977.2`, hepatitis B virus, at **70.46% genome coverage and 5306&times; depth**. Phase 2 resolved it further to `AJ131956.1`, HBV serotype _ayw3_, at 70.96% coverage and 5111&times; depth: a high-confidence strain-level call by the pipeline's own criteria.

<div class="pf-callout">
<h4><i class="fa-solid fa-screwdriver-wrench"></i> What porting actually involved</h4>
<p>Rebuilding the environment around current tool versions, scripting the download and construction of the large reference databases (hg38, UniVec, viral RefSeq), tracking down the bugs that appeared in the process (documented in <code>docs/BUGFIXES.md</code>), and writing setup documentation. It also meant being careful about licensing: the upstream work is GPL, so Moh_Vir is GPL, and NOTICE.md explains why.</p>
</div>

<p class="pf-small"><a href="{{ '/work/' | relative_url }}">&larr; Back to all work</a></p>
