---
layout: page
title: vision
permalink: /vision/
nav: true
nav_order: 5
description: The question I want to spend my career on, how each project so far has led to it, and the roles where I can contribute most.
mermaid:
  enabled: true
  zoomable: false
toc:
  sidebar: left
---

<p class="pf-quote">How do a person's own genes and the microbes living in them together decide whether they stay healthy?</p>

<p class="pf-lead">That is the question I want to spend my career on. It is not an abstract interest: it is the point where everything I have already done converges, and I am lucky enough to be sitting on both halves of the data needed to attack it.</p>

## Why this question

We have spent two decades learning that the microbiome matters for immunity, metabolism and inflammation, and another two decades learning to read the human genome. The two fields are still largely separate. Yet the obvious everyday observation is that two people with similar diets and similar lives can carry very different microbial communities, and only one of them gets ill.

Part of that difference is almost certainly written in the host genome, in the genes that govern the mucosal barrier, immune recognition and what nutrients reach the gut. Finding those links would change what we can do: it would let us predict who is vulnerable to dysbiosis, and design interventions aimed at the person rather than at an average.

<div class="pf-callout">
<h4><i class="fa-solid fa-location-crosshairs"></i> Where I already am</h4>
<p>At Anderson Diagnostics I already sit on both halves of this question, in the same clinical cohorts. See my <a href="{{ '/projects/human-variants/' | relative_url }}">human variant-calling work</a> for what that looks like in practice. What a PhD would give me is what the day job cannot: time to follow an association past its first correlation, test a mechanism rather than only observe a pattern, and validate a finding experimentally instead of leaving it computational.</p>
</div>

## How everything so far feeds in

Each project taught me one piece of what this question needs.

```mermaid
flowchart LR
    A["Clinical metagenomics<br/>who is in the community"] --> E["Host genome x microbiome<br/>in health and disease"]
    B["Human variant calling<br/>what the host carries"] --> E
    C["lncRNA transcriptomics<br/>how gene expression is tuned"] --> E
    D["Pathogen genomics and AMR<br/>what the dangerous members do"] --> E
    E --> F["Predict who is vulnerable"]
    E --> G["Design targeted interventions"]
```

<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-microscope"></i></span>
    <h3>From metagenomics</h3>
    <p>How to measure a microbial community reliably enough to compare people: amplicon and shotgun, short and long reads, and the validation that makes the numbers mean something.</p>
    <div class="pf-evidence"><a href="{{ '/projects/clinical-metagenomics/' | relative_url }}">Clinical metagenomics platform</a></div>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-dna"></i></span>
    <h3>From human genomics</h3>
    <p>How to get from raw reads to a trustworthy variant list, and how much of the apparent signal is technical if you skip a step.</p>
    <div class="pf-evidence"><a href="{{ '/projects/human-variants/' | relative_url }}">Human germline variant analysis</a></div>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-snowflake"></i></span>
    <h3>From regulatory genomics</h3>
    <p>That the interesting regulation is often not in the protein-coding genes at all, and how to find non-coding candidates in a species whose annotation is incomplete.</p>
    <div class="pf-evidence"><a href="{{ '/projects/hibernation-lncrna/' | relative_url }}">lncRNAs in hibernating muscle</a></div>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-shield-virus"></i></span>
    <h3>From pathogen genomics</h3>
    <p>That a community is not neutral: some members carry resistance and virulence, and tracking them is its own discipline.</p>
    <div class="pf-evidence"><a href="{{ '/projects/tb-wgs-pipeline/' | relative_url }}">TB drug resistance</a> &middot; <a href="{{ '/projects/typhi-outbreak/' | relative_url }}">Outbreak genomics</a></div>
  </div>
</div>

## Three threads I want to pull

<ol class="pf-steps pf-escalate">
  <li><strong>Host&ndash;microbiome interaction</strong>Which human genetic variants shape microbial community structure, and through which mechanisms: barrier function, immune recognition, nutrient availability?</li>
  <li><strong>Regulatory genomics</strong>How do non-coding RNAs and other regulatory elements mediate the host's response to its microbes, and to stress more generally?</li>
  <li><strong>Translational infectious disease</strong>How does that understanding reach a patient, as a risk prediction, a diagnostic, or a targeted intervention?</li>
</ol>

## What I am looking for

I am open to several kinds of next step, and genuinely interested in all of them.

<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-graduation-cap"></i></span>
    <h3>A PhD position</h3>
    <p>In host&ndash;microbiome interaction, regulatory genomics, computational genomics or translational microbiome science. I would bring a working knowledge of clinical sequencing data, pipeline engineering, and the wet lab that produces the samples.</p>
    <div class="pf-evidence">Download my <a href="{{ '/assets/pdf/Mohammed_Muddassir_Iqbal_Academic_CV.pdf' | relative_url }}">academic CV</a>.</div>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-flask"></i></span>
    <h3>A Research Associate or Project Associate role</h3>
    <p>On a funded research project in microbiome science, pathogen genomics or regulatory genomics, where I can keep working hands-on with sequencing data while contributing to the project's own publications and grant deliverables.</p>
    <div class="pf-evidence">Download my <a href="{{ '/assets/pdf/Mohammed_Muddassir_Iqbal_Academic_CV.pdf' | relative_url }}">academic CV</a>.</div>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-building-columns"></i></span>
    <h3>A research and development role</h3>
    <p>In genomics, diagnostics or biotechnology, where my skills are used fully and I keep growing with the organisation. I am at my best building something that people depend on and making it trustworthy.</p>
    <div class="pf-evidence">Download my <a href="{{ '/assets/pdf/Mohammed_Muddassir_Iqbal_Resume.pdf' | relative_url }}">industry r&eacute;sum&eacute;</a>.</div>
  </div>
</div>

<div class="pf-section">
<span class="pf-kicker">What I bring</span>
<h2>Why I would be useful on a team</h2>
<div class="pf-grid">
  <div class="pf-card"><h4><i class="fa-solid fa-box-archive"></i> I build things that last</h4><p>Containerised, version-pinned, documented pipelines, because research that cannot be reproduced is not finished.</p></div>
  <div class="pf-card"><h4><i class="fa-solid fa-magnifying-glass-chart"></i> I am sceptical of my own results</h4><p>I benchmark before I deploy, I say which assay is the weakest, and I mark what has not been validated. A finding I cannot defend is not worth having.</p></div>
  <div class="pf-card"><h4><i class="fa-solid fa-hand-holding-heart"></i> I work where it reaches people</h4><p>Everything on this site started as a patient sample or an outbreak. That is the kind of problem I want to keep working on.</p></div>
</div>
</div>

<p class="pf-small">If this overlaps with your work, my contact details are on the <a href="{{ '/' | relative_url }}">home page</a>.</p>
