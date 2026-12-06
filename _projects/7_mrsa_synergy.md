---
layout: page
title: Cutting the antibiotic dose against MRSA
permalink: /projects/mrsa-synergy/
description: "My M.Sc. dissertation: pairing linezolid with silver nanoparticles green-synthesised from Nigella sativa, so that far less antibiotic does the same work against MRSA."
category: research
importance: 2
icon: fa-solid fa-shield-virus
tags: [MRSA, AMR, Silver nanoparticles, Nigella sativa, MIC, Synergy]
toc:
  sidebar: left
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url | bust_file_cache }}">

<p class="pf-lead">Every unnecessary milligram of an antibiotic is selection pressure for the next resistant strain. So instead of looking for a new drug, I asked a narrower question: can a second agent let an existing one work at a far smaller dose? Against MRSA, the answer was yes.</p>

<p class="pf-chips" style="display:flex"><span class="pf-chip">M.Sc. Microbiology dissertation</span> <span class="pf-chip">Bharath Institute of Higher Education and Research</span> <span class="pf-chip">Guide: Dr. R. Senthil Kumaran</span> <span class="pf-chip">Submitted April 2024</span></p>

## Why MRSA, and why not just a stronger dose

<em>Staphylococcus aureus</em> lives harmlessly on many of us until it does not. The methicillin-resistant form is resistant to the beta-lactams, spreads in both hospitals and the community, and leaves a narrow set of drugs that still work. Linezolid is one of them, which is exactly why it is worth protecting: the more it is used, and the higher the dose, the sooner resistance to it becomes common.

Silver kills bacteria by a different route from any antibiotic, damaging the cell envelope and generating oxidative stress. Two mechanisms acting together can need less of each, and a pathogen is far less likely to evolve its way around both at once.

<div class="pf-flow" aria-label="Study design">
  <div class="pf-flow-step"><i class="fa-solid fa-hospital"></i><strong>Isolate</strong><span>MRSA collected from clinical samples under standard operating protocol</span></div>
  <div class="pf-flow-arrow" aria-hidden="true"><i class="fa-solid fa-chevron-right"></i></div>
  <div class="pf-flow-step"><i class="fa-solid fa-seedling"></i><strong>Green synthesis</strong><span>AgNPs reduced from silver nitrate by <em>Nigella sativa</em> seed extract</span></div>
  <div class="pf-flow-arrow" aria-hidden="true"><i class="fa-solid fa-chevron-right"></i></div>
  <div class="pf-flow-step"><i class="fa-solid fa-wave-square"></i><strong>Characterise</strong><span>UV&ndash;Vis spectrophotometry, stability tracked to day 5</span></div>
  <div class="pf-flow-arrow" aria-hidden="true"><i class="fa-solid fa-chevron-right"></i></div>
  <div class="pf-flow-step"><i class="fa-solid fa-vial-circle-check"></i><strong>Test</strong><span>Well diffusion, MIC for each agent, synergy, then the conjugate</span></div>
</div>

## Making the nanoparticles from a seed

Rather than reducing silver chemically, I let the plant do it. Ground <em>Nigella sativa</em> seed was extracted into water at 60&nbsp;&deg;C and shaken overnight; adding silver nitrate to that extract, then leaving it in the dark, produced silver nanoparticles with the seed's own compounds acting as reducing and capping agents.

<div class="pf-callout">
<h4><i class="fa-solid fa-wave-square"></i> How I knew it had worked</h4>
<p>Silver nanoparticles have a characteristic surface plasmon resonance. The preparation showed a clear <strong>absorbance peak at 450&nbsp;nm</strong>, and crucially that peak was still there at 24 hours, 48 hours, day 3 and day 5. A colloid that stays put for five days is a colloid you can actually test with.</p>
</div>

## Result 1: each agent alone

Agar well diffusion, four volumes of each agent against the same isolate.

<div class="pf-figscroll">
<svg class="pf-svg" viewBox="0 0 720 292" role="img" aria-labelledby="zoiT zoiD" style="max-width:720px">
  <title id="zoiT">Zone of inhibition against MRSA by agent and volume</title>
  <desc id="zoiD">Grouped column chart. Linezolid gives zones of 42 to 49 mm across 25 to 100 microlitres, while silver nanoparticles give 15 to 20 mm over the same volumes. Values are in the table below.</desc>
  <g class="muted" font-size="11">
    <line class="grid" x1="64" y1="232.0" x2="700" y2="232.0" stroke-width="1"/>
    <text x="56" y="236.0" text-anchor="end">0</text>
    <line class="grid" x1="64" y1="192.8" x2="700" y2="192.8" stroke-width="1"/>
    <text x="56" y="196.8" text-anchor="end">10</text>
    <line class="grid" x1="64" y1="153.6" x2="700" y2="153.6" stroke-width="1"/>
    <text x="56" y="157.6" text-anchor="end">20</text>
    <line class="grid" x1="64" y1="114.4" x2="700" y2="114.4" stroke-width="1"/>
    <text x="56" y="118.4" text-anchor="end">30</text>
    <line class="grid" x1="64" y1="75.2" x2="700" y2="75.2" stroke-width="1"/>
    <text x="56" y="79.2" text-anchor="end">40</text>
    <line class="grid" x1="64" y1="36.0" x2="700" y2="36.0" stroke-width="1"/>
    <text x="56" y="40.0" text-anchor="end">50</text>
    <text x="20" y="134" text-anchor="middle" transform="rotate(-90 20 134)">zone of inhibition (mm)</text>
  </g>
  <g><title>Silver nanoparticles, 25 µl: 15 mm</title><path d="M118.5,232.0 V177.2 A4,4 0 0 1 122.5,173.2 H138.5 A4,4 0 0 1 142.5,177.2 V232.0 Z" class="fill-s1"/></g>
  <g><title>Linezolid, 25 µl: 42 mm</title><path d="M144.5,232.0 V71.4 A4,4 0 0 1 148.5,67.4 H164.5 A4,4 0 0 1 168.5,71.4 V232.0 Z" class="fill-s2"/></g>
  <text x="143.5" y="252" text-anchor="middle" class="muted" font-size="11">25 µl</text>
  <g><title>Silver nanoparticles, 50 µl: 16 mm</title><path d="M277.5,232.0 V173.3 A4,4 0 0 1 281.5,169.3 H297.5 A4,4 0 0 1 301.5,173.3 V232.0 Z" class="fill-s1"/></g>
  <g><title>Linezolid, 50 µl: 45 mm</title><path d="M303.5,232.0 V59.6 A4,4 0 0 1 307.5,55.6 H323.5 A4,4 0 0 1 327.5,59.6 V232.0 Z" class="fill-s2"/></g>
  <text x="302.5" y="252" text-anchor="middle" class="muted" font-size="11">50 µl</text>
  <g><title>Silver nanoparticles, 75 µl: 18 mm</title><path d="M436.5,232.0 V165.4 A4,4 0 0 1 440.5,161.4 H456.5 A4,4 0 0 1 460.5,165.4 V232.0 Z" class="fill-s1"/></g>
  <g><title>Linezolid, 75 µl: 47 mm</title><path d="M462.5,232.0 V51.8 A4,4 0 0 1 466.5,47.8 H482.5 A4,4 0 0 1 486.5,51.8 V232.0 Z" class="fill-s2"/></g>
  <text x="461.5" y="252" text-anchor="middle" class="muted" font-size="11">75 µl</text>
  <g><title>Silver nanoparticles, 100 µl: 20 mm</title><path d="M595.5,232.0 V157.6 A4,4 0 0 1 599.5,153.6 H615.5 A4,4 0 0 1 619.5,157.6 V232.0 Z" class="fill-s1"/></g>
  <text x="607.5" y="146.6" text-anchor="middle" class="ink" font-size="11" font-weight="600">20</text>
  <g><title>Linezolid, 100 µl: 49 mm</title><path d="M621.5,232.0 V43.9 A4,4 0 0 1 625.5,39.9 H641.5 A4,4 0 0 1 645.5,43.9 V232.0 Z" class="fill-s2"/></g>
  <text x="633.5" y="32.9" text-anchor="middle" class="ink" font-size="11" font-weight="600">49</text>
  <text x="620.5" y="252" text-anchor="middle" class="muted" font-size="11">100 µl</text>
  <line x1="64" y1="232.0" x2="700" y2="232.0" class="grid" stroke-width="1.5"/>
  <text x="382" y="272" text-anchor="middle" class="muted" font-size="11">volume loaded into the well</text>
  <g font-size="11" class="muted">
    <rect x="64" y="10" width="11" height="11" rx="2" class="fill-s1"/><text x="81" y="20">Silver nanoparticles</text>
    <rect x="224" y="10" width="11" height="11" rx="2" class="fill-s2"/><text x="241" y="20">Linezolid</text>
  </g>
</svg>
</div>

<p class="pf-note">Zones measured after 24 h. A gentamicin positive control at 20 &micro;l gave a 25 mm zone.</p>

**Linezolid is the stronger agent by a wide margin**, 42&ndash;49 mm against the nanoparticles' 15&ndash;20 mm. That is the expected result for a clinical antibiotic against a plant-synthesised nanoparticle, and it is not the interesting part. The interesting part is what happens when they are combined, because the goal was never to replace linezolid: it was to need less of it.

## Result 2: dose&ndash;response for all three preparations

Minimum inhibitory concentration in 96-well plates, read at 600 nm, with inhibition calculated as (control &minus; test) / control &times; 100.

<div class="pf-figscroll">
<svg class="pf-svg" viewBox="0 0 720 258" role="img" aria-labelledby="micT micD" style="max-width:720px">
  <title id="micT">Dose-response: percentage inhibition of MRSA for each agent</title>
  <desc id="micD">Three panels sharing one vertical scale of percentage inhibition. Silver nanoparticles reach 87 percent at 100 microlitres; linezolid alone reaches 89 percent at 2 microlitres; the conjugate reaches 88 percent at 1.5 microlitres and 95 percent at 20. Each panel has its own concentration axis because the ranges differ. Values are in the table below.</desc>
  <g>
    <text x="52" y="22" class="ink" font-size="11.5" font-weight="600">Silver nanoparticles</text>
    <line class="grid" x1="52" y1="186.0" x2="210" y2="186.0" stroke-width="1"/>
    <text x="44" y="190.0" text-anchor="end" class="muted" font-size="10.5">0</text>
    <line class="grid" x1="52" y1="115.0" x2="210" y2="115.0" stroke-width="1"/>
    <text x="44" y="119.0" text-anchor="end" class="muted" font-size="10.5">50</text>
    <line class="grid" x1="52" y1="44.0" x2="210" y2="44.0" stroke-width="1"/>
    <text x="44" y="48.0" text-anchor="end" class="muted" font-size="10.5">100</text>
    <path d="M52.0,186.0 L83.6,108.5 L115.2,77.6 L146.8,75.9 L178.4,72.2 L210.0,62.3" fill="none" class="line-s1" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/>
    <g><title>0 µl: 0% inhibition</title><circle cx="52.0" cy="186.0" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>20 µl: 54.57% inhibition</title><circle cx="83.6" cy="108.5" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>40 µl: 76.37% inhibition</title><circle cx="115.2" cy="77.6" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>60 µl: 77.51% inhibition</title><circle cx="146.8" cy="75.9" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>80 µl: 80.14% inhibition</title><circle cx="178.4" cy="72.2" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>100 µl: 87.1% inhibition</title><circle cx="210.0" cy="62.3" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <text x="210.0" y="52.3" text-anchor="end" class="ink" font-size="11" font-weight="600">87.1%</text>
    <line x1="52" y1="186.0" x2="210" y2="186.0" class="grid" stroke-width="1.5"/>
    <text x="52" y="204" class="muted" font-size="10.5">0</text>
    <text x="210" y="204" text-anchor="end" class="muted" font-size="10.5">100</text>
    <text x="131" y="222" text-anchor="middle" class="muted" font-size="10.5">µl of AgNP</text>
  </g>
  <g>
    <text x="280" y="22" class="ink" font-size="11.5" font-weight="600">Linezolid alone</text>
    <line class="grid" x1="280" y1="186.0" x2="438" y2="186.0" stroke-width="1"/>
    <line class="grid" x1="280" y1="115.0" x2="438" y2="115.0" stroke-width="1"/>
    <line class="grid" x1="280" y1="44.0" x2="438" y2="44.0" stroke-width="1"/>
    <path d="M280.0,186.0 L359.0,64.3 L378.8,63.7 L398.5,62.2 L418.2,59.5 L438.0,58.9" fill="none" class="line-s1" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/>
    <g><title>0 µl: 0% inhibition</title><circle cx="280.0" cy="186.0" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>1 µl: 85.7% inhibition</title><circle cx="359.0" cy="64.3" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>1.25 µl: 86.16% inhibition</title><circle cx="378.8" cy="63.7" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>1.5 µl: 87.2% inhibition</title><circle cx="398.5" cy="62.2" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>1.75 µl: 89.07% inhibition</title><circle cx="418.2" cy="59.5" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>2 µl: 89.49% inhibition</title><circle cx="438.0" cy="58.9" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <text x="438.0" y="48.9" text-anchor="end" class="ink" font-size="11" font-weight="600">89.49%</text>
    <line x1="280" y1="186.0" x2="438" y2="186.0" class="grid" stroke-width="1.5"/>
    <text x="280" y="204" class="muted" font-size="10.5">0</text>
    <text x="438" y="204" text-anchor="end" class="muted" font-size="10.5">2</text>
    <text x="359" y="222" text-anchor="middle" class="muted" font-size="10.5">µl of linezolid</text>
  </g>
  <g>
    <text x="508" y="22" class="ink" font-size="11.5" font-weight="600">Linezolid–AgNP conjugate</text>
    <line class="grid" x1="508" y1="186.0" x2="666" y2="186.0" stroke-width="1"/>
    <line class="grid" x1="508" y1="115.0" x2="666" y2="115.0" stroke-width="1"/>
    <line class="grid" x1="508" y1="44.0" x2="666" y2="44.0" stroke-width="1"/>
    <path d="M508.0,186.0 L515.9,136.0 L516.7,118.6 L517.5,100.2 L518.3,85.0 L519.1,73.3 L519.9,60.5 L527.8,60.2 L535.6,58.1 L539.6,57.4 L555.4,56.9 L579.1,55.7 L610.7,53.8 L626.5,53.2 L666.0,51.5" fill="none" class="line-s1" stroke-width="2" stroke-linejoin="round" stroke-linecap="round"/>
    <g><title>0 µl: 0% inhibition</title><circle cx="508.0" cy="186.0" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>1 µl: 35.2% inhibition</title><circle cx="515.9" cy="136.0" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>1.1 µl: 47.47% inhibition</title><circle cx="516.7" cy="118.6" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>1.2 µl: 60.39% inhibition</title><circle cx="517.5" cy="100.2" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>1.3 µl: 71.16% inhibition</title><circle cx="518.3" cy="85.0" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>1.4 µl: 79.4% inhibition</title><circle cx="519.1" cy="73.3" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>1.5 µl: 88.38% inhibition</title><circle cx="519.9" cy="60.5" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>2.5 µl: 88.57% inhibition</title><circle cx="527.8" cy="60.2" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>3.5 µl: 90.07% inhibition</title><circle cx="535.6" cy="58.1" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>4 µl: 90.54% inhibition</title><circle cx="539.6" cy="57.4" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>6 µl: 90.91% inhibition</title><circle cx="555.4" cy="56.9" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>9 µl: 91.76% inhibition</title><circle cx="579.1" cy="55.7" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>13 µl: 93.07% inhibition</title><circle cx="610.7" cy="53.8" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>15 µl: 93.53% inhibition</title><circle cx="626.5" cy="53.2" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <g><title>20 µl: 94.75% inhibition</title><circle cx="666.0" cy="51.5" r="4" class="mark-s1" stroke="var(--global-bg-color)" stroke-width="2"/></g>
    <text x="666.0" y="41.5" text-anchor="end" class="ink" font-size="11" font-weight="600">94.75%</text>
    <line x1="508" y1="186.0" x2="666" y2="186.0" class="grid" stroke-width="1.5"/>
    <text x="508" y="204" class="muted" font-size="10.5">0</text>
    <text x="666" y="204" text-anchor="end" class="muted" font-size="10.5">20</text>
    <text x="587" y="222" text-anchor="middle" class="muted" font-size="10.5">µl of conjugate</text>
  </g>
  <text x="14" y="115" text-anchor="middle" class="muted" font-size="11" transform="rotate(-90 14 115)">inhibition (%)</text>
</svg>
</div>

<p class="pf-note">Each agent is plotted against its own concentration range, because the ranges differ by more than an order of magnitude. Putting them on one axis would imply a comparison the data do not support.</p>

<details class="pf-details">
<summary>Table view: all measured inhibition values</summary>
<div class="pf-table-wrap">
<table class="pf-table pf-matrix">
<thead><tr><th>Silver nanoparticles (&micro;l)</th><th>Inhibition</th><th>Linezolid (&micro;l)</th><th>Inhibition</th><th>Conjugate (&micro;l)</th><th>Inhibition</th></tr></thead>
<tbody>
<tr><td>20</td><td>54.57%</td><td>1.00</td><td>85.70%</td><td>1.0</td><td>35.20%</td></tr>
<tr><td>40</td><td>76.37%</td><td>1.25</td><td>86.16%</td><td>1.1</td><td>47.47%</td></tr>
<tr><td>60</td><td>77.51%</td><td>1.50</td><td>87.20%</td><td>1.2</td><td>60.39%</td></tr>
<tr><td>80</td><td>80.14%</td><td>1.75</td><td>89.07%</td><td>1.3</td><td>71.16%</td></tr>
<tr><td>100</td><td>87.10%</td><td>2.00</td><td>89.49%</td><td>1.4</td><td>79.40%</td></tr>
<tr><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>1.5</td><td>88.38%</td></tr>
<tr><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>2.5</td><td>88.57%</td></tr>
<tr><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>3.5</td><td>90.07%</td></tr>
<tr><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>4.0</td><td>90.54%</td></tr>
<tr><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>6.0</td><td>90.91%</td></tr>
<tr><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>9.0</td><td>91.76%</td></tr>
<tr><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>13.0</td><td>93.07%</td></tr>
<tr><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>15.0</td><td>93.53%</td></tr>
<tr><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>&mdash;</td><td>20.0</td><td>94.75%</td></tr>
</tbody>
</table>
</div>
<p class="pf-note">Zone of inhibition, agar well diffusion: AgNP 15, 16, 18 and 20 mm at 25, 50, 75 and 100 &micro;l; linezolid 42, 45, 47 and 49 mm at the same volumes.</p>
</details>

## Result 3: the conjugate, and why it is the point

The two agents showed a synergistic pattern when tested together, so I conjugated them: **4 ml of the nanoparticle preparation to 0.2 ml of linezolid**, stirred and left overnight in the dark. That is a 20:1 mixture, so linezolid makes up under 5% of the conjugate by volume.

<div class="pf-tiles">
  <div class="pf-tile"><p class="pf-tile-label">Linezolid alone, at 1.0 &micro;l</p><p class="pf-tile-value">85.7%</p><p class="pf-tile-note">Inhibition of the MRSA isolate</p></div>
  <div class="pf-tile"><p class="pf-tile-label">Conjugate, at 1.5 &micro;l</p><p class="pf-tile-value">88.4%</p><p class="pf-tile-note">Which contains only about 0.07 &micro;l of linezolid</p></div>
  <div class="pf-tile"><p class="pf-tile-label">Linezolid needed for the same effect</p><p class="pf-tile-value">~14&times; less</p><p class="pf-tile-note">My calculation from the 20:1 conjugation ratio</p></div>
  <div class="pf-tile"><p class="pf-tile-label">Conjugate ceiling, at 20 &micro;l</p><p class="pf-tile-value">94.8%</p><p class="pf-tile-note">Higher than either agent reached alone</p></div>
</div>

Both components are below their own effective dose inside that 1.5 &micro;l: roughly 0.07 &micro;l of linezolid, against the 1.0 &micro;l it needed by itself, and about 1.4 &micro;l of nanoparticle suspension, against the 20 &micro;l at which it managed 55%. Neither would do much alone. Together they inhibited the isolate better than linezolid did at fourteen times the dose, which is what synergy looks like in practice, and it is the result that matters for resistance.

<div class="pf-callout">
<h4><i class="fa-solid fa-scale-unbalanced"></i> Being honest about the limits</h4>
<ul>
<li>This was <strong>one clinical MRSA isolate</strong>, tested <em>in vitro</em>. It is a proof of principle, not a general claim about MRSA.</li>
<li>Concentrations are reported as volumes of each preparation, as in the dissertation, rather than as mass per volume, so the comparison is internal to the study.</li>
<li>The fourteen-fold figure is <strong>my own calculation</strong> from the stated 20:1 conjugation ratio, not a separately measured quantity.</li>
<li>Silver nanoparticles carry real cytotoxicity questions. Nothing here speaks to safety in an animal, let alone a patient, and the dissertation says as much: more work is needed on the safe use of combined antimicrobials.</li>
</ul>
</div>

## What it led to

Working on resistance at the bench is what pushed me towards working on it in data. A plate assay can tell you that two agents cooperate against one isolate. It cannot tell you which resistance mutations are circulating in a hospital this month, or whether two patients have the same strain. Those questions need sequencing, and they are what I work on now, through <a href="{{ '/projects/tb-wgs-pipeline/' | relative_url }}">TB drug-resistance genomics</a> and <a href="{{ '/projects/typhi-outbreak/' | relative_url }}">outbreak investigation</a>.

<p class="pf-small"><a href="{{ '/work/' | relative_url }}">&larr; Back to all work</a></p>
