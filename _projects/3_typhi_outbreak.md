---
layout: page
title: Tracing a fatal typhoid outbreak
permalink: /projects/typhi-outbreak/
description: Genomic epidemiology of a fatal hospital outbreak of Salmonella enterica serovar Typhi, using genotyping, cgMLST, cgLIN codes and resistome profiling.
category: clinical
importance: 3
icon: fa-solid fa-sitemap
tags: [Genomic epidemiology, cgMLST, cgLIN, Resistome, Outbreak]
mermaid:
  enabled: true
  zoomable: false
toc:
  sidebar: left
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url | bust_file_cache }}">

<p class="pf-lead">When patients in one hospital fall ill with typhoid and one of them dies, two questions follow immediately: are these cases the same strain, and what is it resistant to? Genome sequencing answers both, and it answers them at a resolution that no phenotypic method can reach.</p>

<div class="pf-callout">
<h4><i class="fa-solid fa-user-shield"></i> About this case</h4>
<p>Shown with my employer's permission. No patient information, no dates, no location details and no isolate identifiers appear here: this page describes the <strong>method</strong> and my contribution to it. A manuscript is in preparation, with me as a co-author.</p>
</div>

## Why typhoid genomics matters

<em>Salmonella enterica</em> serovar Typhi causes an estimated nine million illnesses a year. Two things make the genomic view essential: outbreaks are often invisible to routine typing because so many cases look alike, and resistance in this organism has been escalating, from chloramphenicol through to extensively drug-resistant strains that remove most oral options. Knowing which lineage you are facing changes the treatment and the infection-control response.

## The analysis

```mermaid
flowchart TD
    A["Isolates from the outbreak"] --> B["Whole-genome sequencing"]
    B --> C["Read QC and assembly"]
    C --> D["Genotyping<br/>GenoTyphi lineage scheme"]
    C --> E["Core-genome MLST<br/>allele calling across the core genome"]
    C --> F["Resistome profiling<br/>AMR determinant genes"]
    E --> G["cgLIN code assignment<br/>hierarchical, stable lineage address"]
    D --> H["Is this one strain or several?"]
    G --> H
    H --> I["Transmission inference"]
    F --> J["Resistance profile"]
    I --> K["Infection-control action<br/>and manuscript"]
    J --> K
```

### The four layers, and what each one adds

<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-tags"></i></span>
    <h3>Genotyping</h3>
    <p>Places each isolate in the global <em>S.</em> Typhi population structure. This is the coarse answer: which known lineage are we dealing with, and has it been seen before in this region?</p>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-barcode"></i></span>
    <h3>Core-genome MLST</h3>
    <p>Instead of the seven genes of classical MLST, cgMLST calls alleles across the whole core genome. Two isolates separated by a handful of allele differences are plausibly the same transmission chain; hundreds of differences rule it out.</p>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-diagram-project"></i></span>
    <h3>cgLIN codes</h3>
    <p>A hierarchical "address" for each genome, like a postcode that gets more specific at each level. Unlike a tree rebuilt for every analysis, a LIN code is stable and comparable between laboratories and over time.</p>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-pills"></i></span>
    <h3>Resistome profiling</h3>
    <p>Identifies the AMR determinant genes carried by the outbreak strain, which explains the treatment failures seen clinically and predicts which drugs remain usable.</p>
  </div>
</div>

## My contribution

I performed the bioinformatic analysis: genotyping, cgMLST allele calling, cgLIN code assignment and characterisation of the AMR determinant genes, and I prepared those results for the manuscript now in preparation.

## What this case taught me

<div class="pf-grid">
  <div class="pf-card"><h4>Resolution decides the conclusion</h4><p>At seven loci these isolates would have looked identical to many unrelated strains. The core genome is what makes "same outbreak" a defensible statement.</p></div>
  <div class="pf-card"><h4>Nomenclature is infrastructure</h4><p>cgLIN codes let a result mean the same thing in another laboratory next year. That is what makes genomic surveillance cumulative rather than one-off.</p></div>
  <div class="pf-card"><h4>Genomics has to reach the ward</h4><p>The analysis mattered because it fed infection control, not because it produced a tree.</p></div>
</div>

<p class="pf-small"><a href="{{ '/work/' | relative_url }}">&larr; Back to all work</a></p>
