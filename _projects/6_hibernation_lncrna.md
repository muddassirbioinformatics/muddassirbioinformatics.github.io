---
layout: page
title: lncRNAs in hibernating muscle
permalink: /projects/hibernation-lncrna/
description: "My dissertation: how do Arctic ground squirrels keep their muscle through months of torpor? An RNA-Seq search that recovered ~100 novel long non-coding RNAs and narrowed them to 19 that respond."
category: research
importance: 1
icon: fa-solid fa-snowflake
tags: [RNA-Seq, lncRNA, FEELnc, CPC2, edgeR, Muscle atrophy]
mermaid:
  enabled: true
  zoomable: false
toc:
  sidebar: left
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url | bust_file_cache }}">

<p class="pf-lead">Put a person on bed rest for a month and their muscles waste. An Arctic ground squirrel spends most of the winter barely moving, eating nothing, with a body temperature below freezing, and walks away in spring with its muscle intact. My dissertation asked whether <strong>long non-coding RNAs</strong> are part of how it does that.</p>

<p class="pf-chips" style="display:flex"><span class="pf-chip">PG Diploma dissertation, SRM-DBT Platform</span> <span class="pf-chip">Supervisor: Dr. M. Parani</span> <span class="pf-chip">Jan&ndash;Jul 2025</span> <span class="pf-chip">University Gold Medal</span></p>

## The animal, and why it is the right model

<em>Urocitellus parryii</em> is the most extreme hibernator known among mammals. It can supercool its core body temperature below the freezing point of water without ice forming in its tissues, hold a torpor bout for up to three weeks with metabolism suppressed by roughly 90%, and then rouse itself to euthermia for 12 to 24 hours before dropping back down.

<div class="pf-callout">
<h4><i class="fa-solid fa-circle-question"></i> The puzzle</h4>
<p>In a non-hibernating mammal, months of disuse and fasting would trigger the standard atrophy programme: protein synthesis falls, the ubiquitin&ndash;proteasome system ramps up, mitochondria deteriorate. Hibernators go through the same conditions and do not lose the muscle. Something is holding the catabolic programme back, and most of the research so far has looked only at protein-coding genes.</p>
</div>

### The torpor&ndash;arousal cycle, and where my samples came from

<div class="pf-figscroll">
<svg class="pf-svg" viewBox="0 0 720 268" role="img" aria-labelledby="cycTitle cycDesc" style="max-width:720px">
  <title id="cycTitle">Schematic of the torpor-arousal cycle in the Arctic ground squirrel</title>
  <desc id="cycDesc">Core body temperature across the hibernation season: a euthermic summer-active period near 37 degrees Celsius, a decline into torpor, then repeated deep-torpor bouts below 0 degrees Celsius separated by brief arousals back to euthermia. Three sampled stages are marked: Summer Active, Entering Torpor and Late Torpor. Illustrative schematic, not measured data.</desc>
  <g class="muted" font-size="10.5">
    <line class="grid" x1="70" y1="44.3" x2="700" y2="44.3" stroke-width="1"/>
    <text x="62" y="47.8" text-anchor="end">37 °C</text>
    <line class="grid" x1="70" y1="97.2" x2="700" y2="97.2" stroke-width="1"/>
    <text x="62" y="100.7" text-anchor="end">20 °C</text>
    <line class="grid" x1="70" y1="159.4" x2="700" y2="159.4" stroke-width="1"/>
    <text x="62" y="162.9" text-anchor="end">0 °C</text>
  </g>
  <path d="M70,44.3 L175,44.3 L200,72.3 L225,122.1 L250,168.8 L320,168.8 L335,44.3 L355,44.3 L370,168.8 L440,168.8 L455,44.3 L475,44.3 L490,168.8 L560,168.8 L575,44.3 L595,44.3 L610,168.8 L700,168.8" fill="none" class="line-temp" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/>
  <g class="muted" font-size="10.5" text-anchor="middle">
    <line class="grid" x1="70" y1="190" x2="175" y2="190" stroke-width="1"/>
    <text x="122" y="204">summer active</text>
    <line class="grid" x1="175" y1="190" x2="250" y2="190" stroke-width="1"/>
    <text x="212" y="204">entering torpor</text>
    <line class="grid" x1="250" y1="190" x2="700" y2="190" stroke-width="1"/>
    <text x="475" y="204">torpor bouts broken by brief arousals</text>
  </g>
  <g><title>Summer Active: euthermic, feeding</title>
    <circle cx="120" cy="44.3" r="6" class="mark-met" stroke="var(--global-bg-color)" stroke-width="2"/>
  </g>
  <g><title>Entering Torpor: metabolism falling</title>
    <circle cx="225" cy="122.1" r="6" class="mark-met" stroke="var(--global-bg-color)" stroke-width="2"/>
  </g>
  <g><title>Late Torpor: deep, weeks without moving</title>
    <circle cx="655" cy="168.8" r="6" class="mark-met" stroke="var(--global-bg-color)" stroke-width="2"/>
  </g>
  <g font-size="11" text-anchor="middle">
    <line class="grid" x1="120" y1="53.3" x2="120" y2="215" stroke-width="1"/>
    <text x="120" y="228" class="ink" font-weight="600">Summer Active</text>
    <text x="120" y="242" class="muted">euthermic, feeding</text>
    <line class="grid" x1="225" y1="131.1" x2="225" y2="237" stroke-width="1"/>
    <text x="225" y="250" class="ink" font-weight="600">Entering Torpor</text>
    <text x="225" y="264" class="muted">metabolism falling</text>
    <line class="grid" x1="655" y1="177.8" x2="655" y2="215" stroke-width="1"/>
    <text x="655" y="228" class="ink" font-weight="600">Late Torpor</text>
    <text x="655" y="242" class="muted">deep, weeks without moving</text>
  </g>
</svg>
</div>

<p class="pf-note">Illustrative schematic of the documented physiology, not measured data. It shows where the three stages I analysed sit in the annual cycle. My main comparison was <strong>Summer Active vs Late Torpor</strong>, the two physiological extremes, with Summer Active vs Entering Torpor as a secondary comparison.</p>

## The gap I set out to fill

Long non-coding RNAs are transcripts longer than 200 nucleotides that are not translated into protein. Far from being noise, they regulate transcription, chromatin state and mRNA stability, and in muscle they are known to control differentiation, mitochondrial biogenesis and the response to stress.

In hibernators, though, lncRNAs had been profiled mostly in **brain, liver and brown adipose tissue**. Skeletal muscle, the tissue where the resistance to atrophy is most striking, had been left out. That was the gap.

<div class="pf-grid pf-grid-2">
  <div class="pf-card"><h4><i class="fa-solid fa-bullseye"></i> Aim</h4><p>Identify and characterise lncRNAs associated with transcriptional change in skeletal muscle during hibernation, and work out what they might be regulating.</p></div>
  <div class="pf-card"><h4><i class="fa-solid fa-database"></i> Data</h4><p>Public paired-end RNA-Seq from <em>U. parryii</em> skeletal muscle (NCBI SRA), with four biological replicates per stage, against the GCF_003426925.1 reference assembly and annotation.</p></div>
</div>

## Building a lncRNA pipeline for a non-model species

The problem with lncRNAs in an animal like this is that the genome annotation is incomplete, lncRNAs are poorly conserved between species, and they lack the obvious signals (a long open reading frame, for instance) that make protein-coding genes easy to call. The answer is to assemble transcripts without relying on the annotation, then filter hard.

```mermaid
flowchart TD
    A["RNA-Seq reads, NCBI SRA<br/>4 replicates x 3 stages"] --> B["FastQC<br/>all samples above Q30"]
    B --> C["HISAT2<br/>spliced alignment to U. parryii"]
    C --> D["Qualimap<br/>alignment QC"]
    D --> E["StringTie<br/>per-sample assembly, then merge"]
    E --> F["gffread<br/>keep transcripts >= 200 nt"]
    F --> G["FEELnc<br/>annotation-guided lncRNA filter"]
    F --> H["CPC2<br/>coding-potential filter"]
    G --> I["Consensus: non-coding by BOTH<br/>custom Python subset_gtf.py"]
    H --> I
    I --> J["GffCompare<br/>class codes: intergenic, antisense, intronic"]
    J --> K["featureCounts<br/>transcript-level quantification"]
    K --> L["edgeR<br/>TMM normalisation, DE testing"]
    L --> M["BEDTools<br/>target-gene prediction"]
```

<div class="pf-callout">
<h4><i class="fa-solid fa-filter-circle-xmark"></i> Why two filters instead of one</h4>
<p>FEELnc judges a transcript by its genomic context and structure; CPC2 judges the sequence itself, through open reading frame length, Fickett score and hexamer usage. They fail in different ways. I kept only the transcripts that <strong>both</strong> called non-coding, which costs some sensitivity and buys a much cleaner candidate set, and that trade is the right one when every downstream conclusion rests on these calls.</p>
</div>

### Quality control, before any biology

<div class="pf-tiles">
  <div class="pf-tile"><p class="pf-tile-label">Reads in the analysed sample</p><p class="pf-tile-value">41.6M</p><p class="pf-tile-note">Paired-end, 100 bp</p></div>
  <div class="pf-tile"><p class="pf-tile-label">Mapped to the reference</p><p class="pf-tile-value">79.6%</p><p class="pf-tile-note">33.1M reads; 75.3% mapped as proper pairs</p></div>
  <div class="pf-tile"><p class="pf-tile-label">GC content</p><p class="pf-tile-value">50.0%</p><p class="pf-tile-note">No compositional bias</p></div>
  <div class="pf-tile"><p class="pf-tile-label">General error rate</p><p class="pf-tile-value">0.04%</p><p class="pf-tile-note">Phred scores above Q30 throughout, so no trimming was needed</p></div>
</div>

<div class="pf-tiles">
  <div class="pf-tile"><p class="pf-tile-label">Novel lncRNA candidates recovered</p><p class="pf-tile-value">~100</p><p class="pf-tile-note">Non-coding by both FEELnc and CPC2, absent from the reference annotation</p></div>
  <div class="pf-tile"><p class="pf-tile-label">Differentially expressed, Summer vs Late Torpor</p><p class="pf-tile-value">19</p><p class="pf-tile-note">8 higher in torpor, 11 lower (mean |log<sub>2</sub>FC| &gt; 2)</p></div>
  <div class="pf-tile"><p class="pf-tile-label">Differentially expressed, Summer vs Entering Torpor</p><p class="pf-tile-value">43</p><p class="pf-tile-note">Secondary comparison</p></div>
  <div class="pf-tile"><p class="pf-tile-label">Protein-coding targets predicted</p><p class="pf-tile-value">23</p><p class="pf-tile-note">By cis proximity, antisense or same-strand overlap</p></div>
</div>

## Result: from a hundred candidates to nineteen that matter

The consensus filter left roughly **100 novel lncRNA candidates** in the skeletal-muscle transcriptome: transcripts over 200 nucleotides that both FEELnc and CPC2 judged non-coding, and that the reference annotation did not already know about. That is the discovery set.

Most of them do not change between seasons, and a transcript that does not change is hard to connect to an adaptation. So the second question is which of those hundred actually respond. Comparing Summer Active with Late Torpor and keeping a mean log<sub>2</sub> fold change of at least 2 in either direction narrows the hundred to **19 differentially expressed lncRNAs**: 8 higher in torpor and 11 lower. Those 19 are the ones carried into target prediction below.

<div class="pf-figscroll">
<svg class="pf-svg" viewBox="0 0 720 476" role="img" aria-labelledby="dgeTitle dgeDesc" style="max-width:720px">
  <title id="dgeTitle">Differentially expressed long non-coding RNAs in skeletal muscle, Summer Active versus Late Torpor</title>
  <desc id="dgeDesc">Diverging bar chart of 19 transcripts. 8 are higher in late torpor, up to 8.18 log2 fold change, and 11 are lower, down to minus 11.53. Full values are in the table below the chart.</desc>
  <g class="muted" font-size="11" text-anchor="middle">
    <line class="grid" x1="128.0" y1="44" x2="128.0" y2="438" stroke-width="1"/>
    <text x="128.0" y="456">-12</text>
    <line class="grid" x1="206.0" y1="44" x2="206.0" y2="438" stroke-width="1"/>
    <text x="206.0" y="456">-9</text>
    <line class="grid" x1="284.0" y1="44" x2="284.0" y2="438" stroke-width="1"/>
    <text x="284.0" y="456">-6</text>
    <line class="grid" x1="362.0" y1="44" x2="362.0" y2="438" stroke-width="1"/>
    <text x="362.0" y="456">-3</text>
    <line class="grid" x1="440.0" y1="44" x2="440.0" y2="438" stroke-width="1"/>
    <text x="440.0" y="456">0</text>
    <line class="grid" x1="518.0" y1="44" x2="518.0" y2="438" stroke-width="1"/>
    <text x="518.0" y="456">3</text>
    <line class="grid" x1="596.0" y1="44" x2="596.0" y2="438" stroke-width="1"/>
    <text x="596.0" y="456">6</text>
    <line class="grid" x1="674.0" y1="44" x2="674.0" y2="438" stroke-width="1"/>
    <text x="674.0" y="456">9</text>
    <text x="401" y="472">mean log<tspan baseline-shift="sub" font-size="8">2</tspan> fold change (Late Torpor vs Summer Active)</text>
  </g>
  <line x1="440.0" y1="44" x2="440.0" y2="438" class="grid" stroke-width="1.5"/>
  <g class="muted" font-size="10.5" letter-spacing="0.04em">
    <text x="110" y="36" text-anchor="end">TRANSCRIPT</text>
    <text x="432" y="36" text-anchor="end">LOWER IN TORPOR</text>
    <text x="448" y="36">HIGHER IN TORPOR</text>
  </g>
  <g><title>MSTRG.387.1: log2FC +8.18, target NMI</title>
    <text x="110" y="65" text-anchor="end" class="ink" font-size="11">MSTRG.387.1</text>
    <path d="M440.0,54 H648.7 A4.0,4.0 0 0 1 652.7,58.0 V64.0 A4.0,4.0 0 0 1 648.7,68 H440.0 Z" class="mark-temp"/>
    <text x="660.7" y="65" text-anchor="start" class="ink" font-size="11" font-weight="600">+8.18</text>
  </g>
  <g><title>MSTRG.2975.2: log2FC +7.49, target ACAD10</title>
    <text x="110" y="85" text-anchor="end" class="ink" font-size="11">MSTRG.2975.2</text>
    <path d="M440.0,74 H630.7 A4.0,4.0 0 0 1 634.7,78.0 V84.0 A4.0,4.0 0 0 1 630.7,88 H440.0 Z" class="mark-temp"/>
  </g>
  <g><title>MSTRG.4320.1: log2FC +6.71, target DGKG</title>
    <text x="110" y="105" text-anchor="end" class="ink" font-size="11">MSTRG.4320.1</text>
    <path d="M440.0,94 H610.5 A4.0,4.0 0 0 1 614.5,98.0 V104.0 A4.0,4.0 0 0 1 610.5,108 H440.0 Z" class="mark-temp"/>
  </g>
  <g><title>MSTRG.14310.1: log2FC +6.00, target PCSK4</title>
    <text x="110" y="125" text-anchor="end" class="ink" font-size="11">MSTRG.14310.1</text>
    <path d="M440.0,114 H592.0 A4.0,4.0 0 0 1 596.0,118.0 V124.0 A4.0,4.0 0 0 1 592.0,128 H440.0 Z" class="mark-temp"/>
  </g>
  <g><title>MSTRG.7023.1: log2FC +5.99, target KATNB1</title>
    <text x="110" y="145" text-anchor="end" class="ink" font-size="11">MSTRG.7023.1</text>
    <path d="M440.0,134 H591.7 A4.0,4.0 0 0 1 595.7,138.0 V144.0 A4.0,4.0 0 0 1 591.7,148 H440.0 Z" class="mark-temp"/>
  </g>
  <g><title>MSTRG.2649.1: log2FC +5.59, target TMEM8A</title>
    <text x="110" y="165" text-anchor="end" class="ink" font-size="11">MSTRG.2649.1</text>
    <path d="M440.0,154 H581.3 A4.0,4.0 0 0 1 585.3,158.0 V164.0 A4.0,4.0 0 0 1 581.3,168 H440.0 Z" class="mark-temp"/>
  </g>
  <g><title>MSTRG.14749.1: log2FC +3.48, target TSPYL1</title>
    <text x="110" y="185" text-anchor="end" class="ink" font-size="11">MSTRG.14749.1</text>
    <path d="M440.0,174 H526.5 A4.0,4.0 0 0 1 530.5,178.0 V184.0 A4.0,4.0 0 0 1 526.5,188 H440.0 Z" class="mark-temp"/>
  </g>
  <g><title>MSTRG.1143.1: log2FC +2.17, target BMP7</title>
    <text x="110" y="205" text-anchor="end" class="ink" font-size="11">MSTRG.1143.1</text>
    <path d="M440.0,194 H492.4 A4.0,4.0 0 0 1 496.4,198.0 V204.0 A4.0,4.0 0 0 1 492.4,208 H440.0 Z" class="mark-temp"/>
  </g>
  <g><title>MSTRG.14153.1: log2FC -11.53</title>
    <text x="110" y="225" text-anchor="end" class="ink" font-size="11">MSTRG.14153.1</text>
    <path d="M440.0,214 H144.2 A4.0,4.0 0 0 0 140.2,218.0 V224.0 A4.0,4.0 0 0 0 144.2,228 H440.0 Z" class="mark-met"/>
    <text x="148.2" y="225" text-anchor="start" class="on-fill" font-size="11" font-weight="600">-11.53</text>
  </g>
  <g><title>MSTRG.1340.1: log2FC -11.22, target B3GALNT2</title>
    <text x="110" y="245" text-anchor="end" class="ink" font-size="11">MSTRG.1340.1</text>
    <path d="M440.0,234 H152.3 A4.0,4.0 0 0 0 148.3,238.0 V244.0 A4.0,4.0 0 0 0 152.3,248 H440.0 Z" class="mark-met"/>
  </g>
  <g><title>MSTRG.16463.1: log2FC -10.28</title>
    <text x="110" y="265" text-anchor="end" class="ink" font-size="11">MSTRG.16463.1</text>
    <path d="M440.0,254 H176.7 A4.0,4.0 0 0 0 172.7,258.0 V264.0 A4.0,4.0 0 0 0 176.7,268 H440.0 Z" class="mark-met"/>
  </g>
  <g><title>MSTRG.13613.1: log2FC -8.41, target KLHL25</title>
    <text x="110" y="285" text-anchor="end" class="ink" font-size="11">MSTRG.13613.1</text>
    <path d="M440.0,274 H225.3 A4.0,4.0 0 0 0 221.3,278.0 V284.0 A4.0,4.0 0 0 0 225.3,288 H440.0 Z" class="mark-met"/>
  </g>
  <g><title>MSTRG.11942.1: log2FC -7.93, target TMEM182</title>
    <text x="110" y="305" text-anchor="end" class="ink" font-size="11">MSTRG.11942.1</text>
    <path d="M440.0,294 H237.8 A4.0,4.0 0 0 0 233.8,298.0 V304.0 A4.0,4.0 0 0 0 237.8,308 H440.0 Z" class="mark-met"/>
  </g>
  <g><title>MSTRG.7307.1: log2FC -7.50, target SF1</title>
    <text x="110" y="325" text-anchor="end" class="ink" font-size="11">MSTRG.7307.1</text>
    <path d="M440.0,314 H249.0 A4.0,4.0 0 0 0 245.0,318.0 V324.0 A4.0,4.0 0 0 0 249.0,328 H440.0 Z" class="mark-met"/>
  </g>
  <g><title>MSTRG.5246.1: log2FC -6.66, target CUNH</title>
    <text x="110" y="345" text-anchor="end" class="ink" font-size="11">MSTRG.5246.1</text>
    <path d="M440.0,334 H270.8 A4.0,4.0 0 0 0 266.8,338.0 V344.0 A4.0,4.0 0 0 0 270.8,348 H440.0 Z" class="mark-met"/>
  </g>
  <g><title>MSTRG.16085.1: log2FC -4.93</title>
    <text x="110" y="365" text-anchor="end" class="ink" font-size="11">MSTRG.16085.1</text>
    <path d="M440.0,354 H315.8 A4.0,4.0 0 0 0 311.8,358.0 V364.0 A4.0,4.0 0 0 0 315.8,368 H440.0 Z" class="mark-met"/>
  </g>
  <g><title>MSTRG.16113.1: log2FC -4.56</title>
    <text x="110" y="385" text-anchor="end" class="ink" font-size="11">MSTRG.16113.1</text>
    <path d="M440.0,374 H325.4 A4.0,4.0 0 0 0 321.4,378.0 V384.0 A4.0,4.0 0 0 0 325.4,388 H440.0 Z" class="mark-met"/>
  </g>
  <g><title>MSTRG.5075.1: log2FC -3.36, target ATP4A</title>
    <text x="110" y="405" text-anchor="end" class="ink" font-size="11">MSTRG.5075.1</text>
    <path d="M440.0,394 H356.6 A4.0,4.0 0 0 0 352.6,398.0 V404.0 A4.0,4.0 0 0 0 356.6,408 H440.0 Z" class="mark-met"/>
  </g>
  <g><title>MSTRG.15757.1: log2FC -3.14</title>
    <text x="110" y="425" text-anchor="end" class="ink" font-size="11">MSTRG.15757.1</text>
    <path d="M440.0,414 H362.4 A4.0,4.0 0 0 0 358.4,418.0 V424.0 A4.0,4.0 0 0 0 362.4,428 H440.0 Z" class="mark-met"/>
  </g>
</svg>
</div>

<details class="pf-details">
<summary>Table view: all 19 transcripts with their predicted targets</summary>
<div class="pf-table-wrap">
<table class="pf-table">
<thead><tr><th>Transcript</th><th>Mean log<sub>2</sub>FC</th><th>Direction</th><th>Cis target (&plusmn;100 kb)</th><th>Antisense target</th></tr></thead>
<tbody>
<tr><td>MSTRG.387.1</td><td>+8.18</td><td>Higher in torpor</td><td>NMI</td><td>&mdash;</td></tr>
<tr><td>MSTRG.2975.2</td><td>+7.49</td><td>Higher in torpor</td><td>ACAD10</td><td>ATXN2</td></tr>
<tr><td>MSTRG.4320.1</td><td>+6.71</td><td>Higher in torpor</td><td>DGKG</td><td>CD47</td></tr>
<tr><td>MSTRG.14310.1</td><td>+6.00</td><td>Higher in torpor</td><td>PCSK4</td><td>REEP6</td></tr>
<tr><td>MSTRG.7023.1</td><td>+5.99</td><td>Higher in torpor</td><td>KATNB1</td><td>&mdash;</td></tr>
<tr><td>MSTRG.2649.1</td><td>+5.59</td><td>Higher in torpor</td><td>TMEM8A</td><td>&mdash;</td></tr>
<tr><td>MSTRG.14749.1</td><td>+3.48</td><td>Higher in torpor</td><td>TSPYL1</td><td>&mdash;</td></tr>
<tr><td>MSTRG.1143.1</td><td>+2.17</td><td>Higher in torpor</td><td>BMP7</td><td>&mdash;</td></tr>
<tr><td>MSTRG.15757.1</td><td>&minus;3.14</td><td>Lower in torpor</td><td>&mdash;</td><td>&mdash;</td></tr>
<tr><td>MSTRG.5075.1</td><td>&minus;3.36</td><td>Lower in torpor</td><td>ATP4A</td><td>&mdash;</td></tr>
<tr><td>MSTRG.16113.1</td><td>&minus;4.56</td><td>Lower in torpor</td><td>&mdash;</td><td>&mdash;</td></tr>
<tr><td>MSTRG.16085.1</td><td>&minus;4.93</td><td>Lower in torpor</td><td>&mdash;</td><td>&mdash;</td></tr>
<tr><td>MSTRG.5246.1</td><td>&minus;6.66</td><td>Lower in torpor</td><td>CUNH</td><td>&mdash;</td></tr>
<tr><td>MSTRG.7307.1</td><td>&minus;7.50</td><td>Lower in torpor</td><td>SF1</td><td>&mdash;</td></tr>
<tr><td>MSTRG.11942.1</td><td>&minus;7.93</td><td>Lower in torpor</td><td>TMEM182</td><td>&mdash;</td></tr>
<tr><td>MSTRG.13613.1</td><td>&minus;8.41</td><td>Lower in torpor</td><td>KLHL25</td><td>&mdash;</td></tr>
<tr><td>MSTRG.16463.1</td><td>&minus;10.28</td><td>Lower in torpor</td><td>&mdash;</td><td>&mdash;</td></tr>
<tr><td>MSTRG.1340.1</td><td>&minus;11.22</td><td>Lower in torpor</td><td>B3GALNT2</td><td>TBCE</td></tr>
<tr><td>MSTRG.14153.1</td><td>&minus;11.53</td><td>Lower in torpor</td><td>&mdash;</td><td>&mdash;</td></tr>
</tbody>
</table>
</div>
<p class="pf-note">Mean log<sub>2</sub> fold change across four biological replicate pairs. Three further down-regulated transcripts had targets predicted but fell outside this comparison's fold-change table: MSTRG.5841.1 (antisense PACRG), MSTRG.6853.1 (cis BRD3), MSTRG.13768.2 (cis HNRNPAB) and MSTRG.5357.1 (antisense PRKCQ). A secondary comparison, Summer Active vs Entering Torpor, yielded a further 43 candidate transcripts.</p>
</details>

## From transcript to mechanism: predicting targets

A differentially expressed lncRNA is only interesting if you can say what it might be acting on. lncRNAs commonly work locally, so I predicted targets three ways with BEDTools: **cis** (protein-coding genes within 100 kb on the same strand), **antisense** (overlapping on the opposite strand) and **same-strand overlap**.

<div class="pf-grid pf-grid-2">
  <div class="pf-dir pf-dir-up">
    <h4><span class="pf-dir-mark" aria-hidden="true"></span>Higher in torpor &mdash; protect and maintain</h4>
    <div class="pf-theme">
      <div class="pf-theme-name">Mitochondria, lipids and oxidative stress</div>
      <span class="pf-gene"><i>ACAD10</i> <small>fatty-acid oxidation</small></span>
      <span class="pf-gene"><i>DGKG</i> <small>lipid signalling</small></span>
      <span class="pf-gene"><i>TMBIM1</i> <small>anti-apoptotic, stress protection</small></span>
    </div>
    <div class="pf-theme">
      <div class="pf-theme-name">Cytoskeleton and structure</div>
      <span class="pf-gene"><i>KATNB1</i> <small>microtubule severing</small></span>
      <span class="pf-gene"><i>BMP7</i> <small>anti-inflammatory, regenerative</small></span>
    </div>
    <div class="pf-theme">
      <div class="pf-theme-name">Membranes and organelles</div>
      <span class="pf-gene"><i>REEP6</i> <small>ER shaping, trafficking</small></span>
      <span class="pf-gene"><i>TMEM8A</i></span>
      <span class="pf-gene"><i>CD47</i> <small>&ldquo;don't eat me&rdquo; signal</small></span>
    </div>
    <div class="pf-theme">
      <div class="pf-theme-name">Transcriptional control</div>
      <span class="pf-gene"><i>TSPYL1</i> <small>chromatin remodelling</small></span>
      <span class="pf-gene"><i>NMI</i> <small>STAT co-activator</small></span>
      <span class="pf-gene"><i>ATXN2</i> <small>RNA stability</small></span>
      <span class="pf-gene"><i>PCSK4</i></span>
    </div>
  </div>
  <div class="pf-dir pf-dir-down">
    <h4><span class="pf-dir-mark" aria-hidden="true"></span>Lower in torpor &mdash; switch off what costs energy</h4>
    <div class="pf-theme">
      <div class="pf-theme-name">Protein turnover and degradation</div>
      <span class="pf-gene"><i>KLHL25</i> <small>ubiquitination</small></span>
      <span class="pf-gene"><i>SF1</i> <small>splicing factor</small></span>
      <span class="pf-gene"><i>HNRNPAB</i> <small>RNA binding</small></span>
    </div>
    <div class="pf-theme">
      <div class="pf-theme-name">Biosynthesis and modification</div>
      <span class="pf-gene"><i>B3GALNT2</i> <small>glycosylation</small></span>
      <span class="pf-gene"><i>TBCE</i> <small>tubulin folding</small></span>
    </div>
    <div class="pf-theme">
      <div class="pf-theme-name">Ion transport and remodelling</div>
      <span class="pf-gene"><i>ATP4A</i> <small>proton pump</small></span>
      <span class="pf-gene"><i>TMEM182</i> <small>muscle remodelling</small></span>
    </div>
    <div class="pf-theme">
      <div class="pf-theme-name">Signalling and chromatin</div>
      <span class="pf-gene"><i>BRD3</i> <small>bromodomain reader</small></span>
      <span class="pf-gene"><i>PRKCQ</i> <small>protein kinase C theta</small></span>
      <span class="pf-gene"><i>PACRG</i></span>
      <span class="pf-gene"><i>CUNH</i></span>
    </div>
  </div>
</div>

## What the pattern suggests

The two lists split along a coherent line, and that coherence is the main result.

Two of the up-regulated transcripts' targets, **DGKG and TMBIM1**, are antioxidant and metabolic genes. Co-expression with those is the most suggestive single observation in the study, because it points at a mechanism for limiting the accumulation of reactive oxygen species during months of inactivity, which is one of the things that damages muscle in an animal that cannot do this.

More broadly, the lncRNAs that **rise** in torpor sit next to genes for mitochondrial fatty-acid oxidation, lipid signalling, cytoskeletal integrity and transcriptional control: exactly the functions an animal would need to keep running if it intends to preserve muscle architecture and burn fat while doing almost nothing else. The ones that **fall** sit next to genes for ubiquitination, glycosylation, splicing and ion transport: energy-hungry housekeeping that a torpid animal can afford to dial down, and, in the case of the ubiquitin pathway, the very machinery that drives disuse atrophy in species that cannot resist it.

<div class="pf-callout">
<h4><i class="fa-solid fa-scale-unbalanced"></i> What this does and does not show</h4>
<p>These are <strong>genomic-context predictions</strong>, not demonstrated regulation. Proximity and antisense overlap make a gene a plausible target; they do not prove the lncRNA acts on it. The target genes' own expression was not measured here, and no functional validation was done. What the study delivers is a prioritised, testable candidate list for a tissue where none existed, which is what it set out to do.</p>
</div>

## Why it matters beyond the squirrel

Muscle wasting from disuse is a problem in human medicine with no good pharmacological answer: sarcopenia in ageing, cancer cachexia, intensive-care and post-surgical immobility, and microgravity in spaceflight. A hibernator solves that problem every winter. If the mechanism is partly non-coding and partly conserved, these candidates point at where to look.

### Where I would take it next

<ol class="pf-steps pf-escalate">
  <li><strong>Measure the targets</strong>Quantify the predicted target genes themselves and test for correlated expression with their lncRNAs.</li>
  <li><strong>Enrichment analysis</strong>GO and KEGG enrichment to test the pathway themes formally rather than by inspection.</li>
  <li><strong>All stages</strong>Extend the full analysis to Entering Torpor and to interbout arousal, for the time course.</li>
  <li><strong>Validate</strong>qPCR on the top candidates, then knockdown or CRISPR in muscle cells to test for causation.</li>
  <li><strong>Cross-species</strong>Ask whether the human orthologous loci carry lncRNAs that respond to disuse.</li>
</ol>

<p class="pf-small"><a href="{{ '/work/' | relative_url }}">&larr; Back to all work</a> &middot; <a href="{{ '/vision/' | relative_url }}">How this shapes my research goals &rarr;</a></p>
