---
layout: page
title: lab bench
permalink: /lab/
nav: true
nav_order: 3
description: "Where I learned what the data mean: clinical microbiology, food safety testing and molecular biology, with photographs from my own training."
images:
  compare: false
  slider: false
mermaid:
  enabled: true
  zoomable: false
toc:
  sidebar: left
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio.css' | relative_url | bust_file_cache }}">

<p class="pf-lead">Before I analysed sequencing data I made the plates, did the staining and read the results. That is why I can tell when a pipeline's output is biologically implausible rather than merely unexpected. The photographs on this page are my own, taken during my training placements.</p>

<div class="pf-tiles">
  <div class="pf-tile"><p class="pf-tile-label">Laboratory placements</p><p class="pf-tile-value">4</p><p class="pf-tile-note">Hospital, food safety, molecular biology and industrial AMR</p></div>
  <div class="pf-tile"><p class="pf-tile-label">Hospital microbiology, 2023</p><p class="pf-tile-value">23</p><p class="pf-tile-note">Days of documented bench work at St. Thomas Hospital</p></div>
  <div class="pf-tile"><p class="pf-tile-label">Culture media worked with</p><p class="pf-tile-value">13+</p><p class="pf-tile-note">Blood, chocolate, MacConkey, CLED, XLD, TCBS, TSI and more</p></div>
  <div class="pf-tile"><p class="pf-tile-label">ISO / IS standards applied</p><p class="pf-tile-value">10</p><p class="pf-tile-note">In an NABL-accredited food testing laboratory</p></div>
</div>

<div class="pf-section" id="hospital">
<span class="pf-kicker">St. Thomas Hospital, Chennai &middot; Feb&ndash;Mar 2023</span>
<h2>Clinical microbiology</h2>
<p>A hospital microbiology laboratory runs on a three-day rhythm, and I worked it from the receiving bench to the report.</p>
</div>

```mermaid
flowchart TD
    A["<b>Day 1</b> &middot; Sample received<br/>urine, body fluid, stool, swab"] --> B["Choose the media<br/>by sample type"]
    B --> C["Streak and incubate<br/>37 degrees C, overnight"]
    C --> D["<b>Day 2</b> &middot; Read the growth<br/>colony morphology"]
    D --> E["Gram stain<br/>shape, arrangement, reaction"]
    E --> F["Biochemical tests<br/>TSI, urease, citrate, indole,<br/>catalase, oxidase, coagulase"]
    F --> G["Antibiotic susceptibility testing<br/>Mueller-Hinton agar"]
    G --> H["<b>Day 3</b> &middot; Confirm the organism"]
    H --> I["Report: organism<br/>plus sensitivity pattern"]
    D -.->|no growth| J["Prepare media,<br/>run quality control"]
```

<div class="pf-section">
<p>Which media a sample goes on depends on what it is. Urine goes onto MacConkey, blood agar and CLED; body fluids onto chocolate, blood and MacConkey; stool adds XLD and TCBS to catch <em>Salmonella</em>, <em>Shigella</em> and <em>Vibrio</em>. Fastidious organisms go into a candle jar for the raised carbon dioxide they need.</p>

<div class="pf-gallery">
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/pseudomonas-quadrant-streak.jpg" alt="A quadrant streak on chocolate agar showing confluent growth in the first quadrant and separated colonies further round the plate." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong>Quadrant streak, <em>Pseudomonas</em>.</strong> The point of streaking in quadrants is to dilute the inoculum across the plate so that single colonies grow separately and can be picked pure.</figcaption></figure>
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/klebsiella-pneumoniae.jpg" alt="A divided agar plate with large mucoid colonies on one half." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong><em>Klebsiella pneumoniae</em>.</strong> The thick mucoid texture comes from the polysaccharide capsule, which is also a virulence factor: it blocks phagocytosis.</figcaption></figure>
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/cons-blood-agar.jpg" alt="Blood agar plate with small white colonies and no clearing of the blood around them." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong>Coagulase-negative staphylococci on blood agar.</strong> The blood stays intact around the colonies, so there is no haemolysis. Separating these from <em>S. aureus</em> is a daily task, because one is often a contaminant and the other rarely is.</figcaption></figure>
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/xld-agar.jpg" alt="XLD agar plate, deep red, divided in two and streaked on both halves." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong>XLD agar.</strong> Xylose lysine deoxycholate is selective and differential for enteric pathogens: most commensals ferment the sugars and turn their surroundings yellow, while <em>Salmonella</em> decarboxylates lysine and stays red, often with black centres from hydrogen sulphide.</figcaption></figure>
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/gram-stain-cocci.jpg" alt="Light micrograph at 100x of purple-stained cocci in clusters and short chains." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong>Gram-positive cocci, oil immersion at 100&times;.</strong> Arrangement is the first clue: grape-like clusters point to staphylococci, chains to streptococci. The purple means the thick peptidoglycan wall held the crystal violet.</figcaption></figure>
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/candida-gram-stain.jpg" alt="Light micrograph of large oval budding yeast cells stained purple." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong><em>Candida</em>, Gram stained.</strong> Much larger than bacteria and visibly budding. Confirming the species needs more: a germ-tube test, or the morphology on a differential agar.</figcaption></figure>
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/aspergillus-niger.jpg" alt="A culture plate with a dark, powdery mould colony surrounded by a pale fringe." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong><em>Aspergillus niger</em>.</strong> From a fumigation-check plate. The black powder is the conidial head; lactophenol cotton blue staining under the microscope shows the conidiophores that confirm it.</figcaption></figure>
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/candle-jar.jpg" alt="Looking down into a metal jar holding culture plates, used to raise carbon dioxide." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong>Candle jar.</strong> A lit candle inside a sealed jar burns down the oxygen and raises carbon dioxide to around 3&ndash;5%, which is what capnophilic organisms such as pneumococci need in order to grow.</figcaption></figure>
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/urine-analyser.jpg" alt="A benchtop urine strip analyser mid-run, with reagent strips beside it." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong>Urine analyser.</strong> In the clinical biochemistry rotation I worked alongside microbiology: urinalysis, complete blood counts, serum and thyroid chemistry, and CRP.</figcaption></figure>
</div>

<details class="pf-details">
<summary>The biochemical tests I used, and what each one asks</summary>
<div class="pf-table-wrap">
<table class="pf-table">
<thead><tr><th>Test</th><th>The question it answers</th><th>How you read it</th></tr></thead>
<tbody>
<tr><td>Catalase</td><td>Does the organism break down hydrogen peroxide?</td><td>Bubbles mean positive: separates staphylococci from streptococci</td></tr>
<tr><td>Coagulase</td><td>Can it clot plasma?</td><td>A clot identifies <em>S. aureus</em> against the other staphylococci</td></tr>
<tr><td>Oxidase</td><td>Does it have cytochrome c oxidase?</td><td>A rapid colour change on the disc; a key <em>Pseudomonas</em> marker</td></tr>
<tr><td>TSI (triple sugar iron)</td><td>Which sugars does it ferment, and does it make H<sub>2</sub>S?</td><td>Slant and butt colour read together, plus black for H<sub>2</sub>S</td></tr>
<tr><td>Urease</td><td>Does it hydrolyse urea?</td><td>Pink within 24 h; rapid positives suggest <em>Helicobacter</em> or <em>Proteus</em></td></tr>
<tr><td>Citrate</td><td>Can it use citrate as its only carbon source?</td><td>Green to blue on the slant as the pH rises</td></tr>
<tr><td>Indole</td><td>Does it convert tryptophan to indole?</td><td>Pink after reagent is positive; classically <em>E. coli</em></td></tr>
<tr><td>AST on Mueller-Hinton agar</td><td>Which antibiotics still work?</td><td>Zone diameters read as sensitive, intermediate or resistant</td></tr>
<tr><td>KOH mount / LPCB</td><td>Is this a fungus, and which one?</td><td>Potassium hydroxide clears host cells; lactophenol cotton blue stains fungal structures</td></tr>
</tbody>
</table>
</div>
<p class="pf-note">I also prepared media (blood and chocolate agar), ran the autoclave, handled biomedical waste segregation, and followed the laboratory's fumigation and quality-monitoring routines.</p>
</details>
</div>

<div class="pf-section" id="food">
<span class="pf-kicker">Eco Tech Labs, Chennai &middot; Aug 2023</span>
<h2>Food safety microbiology</h2>
<p>An NABL-accredited food testing laboratory is a different discipline from a hospital bench: the organisms overlap, but the work is governed by written standards, and the answer has to be defensible in an audit. Every method I used came from a numbered standard, and the laboratory's own results were cross-checked against other laboratories for reproducibility.</p>

<div class="pf-grid">
  <div class="pf-card"><span class="pf-icon"><i class="fa-solid fa-list-check"></i></span><h4>Detection</h4><p>Is this organism present at all? A presence or absence answer for pathogens such as <em>Salmonella</em>, where any amount is a failure.</p></div>
  <div class="pf-card"><span class="pf-icon"><i class="fa-solid fa-calculator"></i></span><h4>Enumeration</h4><p>How many are there? Colony counting on pour plates, for total plate counts, coliforms, yeasts and moulds.</p></div>
  <div class="pf-card"><span class="pf-icon"><i class="fa-solid fa-dice-five"></i></span><h4>MPN</h4><p>Most probable number: a statistical estimate from patterns of growth across replicate dilution tubes, used when counts are too low to plate reliably.</p></div>
</div>

<div class="pf-gallery">
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/food-sample.jpg" alt="A labelled sealed sample bag of chopped vegetables ready for microbiological testing." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong>A sample as it arrives.</strong> Client details are removed at reception and the sample is handled by code. It is then weighed into a sterile diluent and serially diluted following ISO 6887.</figcaption></figure>
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/vrbg-enterobacteriaceae.jpg" alt="An agar plate with many small dark purple-red colonies." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong>Enterobacteriaceae on VRBG agar</strong>, at a 10<sup>&minus;4</sup> dilution. Violet red bile glucose agar is selective: the bile salts suppress Gram-positive organisms, and glucose fermenters produce the dark colonies with precipitate haloes.</figcaption></figure>
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/macconkey-broth-mpn.jpg" alt="A test tube of cloudy MacConkey broth held up to the light." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong>MacConkey broth, MPN series.</strong> Turbidity plus gas in the inverted Durham tube marks a positive. The pattern of positives across the dilution series gives the most probable number per gram.</figcaption></figure>
  <figure class="pf-shot">{% include figure.liquid path="assets/img/lab/colony-counter.jpg" alt="A digital colony counter with an illuminated plate stage and a magnifying lens." class="img-fluid" zoomable=true %}<figcaption class="caption"><strong>Digital colony counter.</strong> Counts are only valid within a defined window per plate, so the dilution has to be chosen to land inside it, which is the practical skill in enumeration.</figcaption></figure>
</div>

<details class="pf-details">
<summary>The standards I worked to</summary>
<div class="pf-table-wrap">
<table class="pf-table">
<thead><tr><th>Standard</th><th>Scope</th></tr></thead>
<tbody>
<tr><td>ISO 4833</td><td>Horizontal method for the enumeration of microorganisms: total plate count at 30&nbsp;&deg;C</td></tr>
<tr><td>ISO 6887</td><td>Preparation of test samples, initial suspension and decimal dilutions</td></tr>
<tr><td>ISO 7218</td><td>General requirements and guidance for microbiological examinations</td></tr>
<tr><td>ISO 11133 (parts 1 and 2)</td><td>Preparation, production, storage and performance testing of culture media</td></tr>
<tr><td>ISO 21528</td><td>Detection and enumeration of <em>Enterobacteriaceae</em></td></tr>
<tr><td>ISO 8261</td><td>Milk and milk products: preparation of samples</td></tr>
<tr><td>ISO 18593</td><td>Sampling techniques from surfaces and the environment</td></tr>
<tr><td>IS 5404, IS 10232</td><td>Indian Standards for yeast and mould counts and for coliform methods</td></tr>
<tr><td>APHA methods</td><td>American Public Health Association reference methods</td></tr>
</tbody>
</table>
</div>
<p class="pf-note">Alongside the methods themselves I learned the system around them: NABL accreditation and audit, media performance testing with reference strains, log books for sample flow, and inter-laboratory reproducibility checks. That is where I first understood quality control as a documented process rather than a good intention, which is exactly what a validated clinical pipeline has to be.</p>
</details>
</div>

<div class="pf-section" id="molecular">
<span class="pf-kicker">Shrimpex Biotech and Avigen Biotech &middot; 2024</span>
<h2>Molecular biology and AMR</h2>
<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-vials"></i></span>
    <h3>Shrimpex Biotech Services, May 2024</h3>
    <p>The molecular skills that sit directly upstream of every pipeline I now write: nucleic-acid extraction, NanoDrop quantification and purity checks, conventional PCR and RT-qPCR, primer design and optimisation, and Sanger sequencing preparation.</p>
    <div class="pf-evidence">Knowing what a poor 260/280 ratio does to a library is the difference between debugging the data and debugging the sample.</div>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-shield-virus"></i></span>
    <h3>Avigen Biotech, Feb&ndash;Mar 2024</h3>
    <p>My M.Sc. industrial thesis on antimicrobial resistance: culturing and plating, UV spectrophotometry, and minimum inhibitory concentration studies.</p>
    <div class="pf-evidence">This work runs alongside my <a href="{{ '/projects/mrsa-synergy/' | relative_url }}">MRSA synergy project</a>, and it is what turned AMR into the thread running through my career.</div>
  </div>
</div>
</div>

<div class="pf-callout">
<h4><i class="fa-solid fa-link"></i> Why this page exists</h4>
<p>Plenty of bioinformaticians have never held a plate, and plenty of microbiologists have never written a pipeline. Having done both, I read a taxonomic profile with the sample preparation in mind, and I design reports for the people who will act on them. <a href="{{ '/work/' | relative_url }}">See how that shows up in my computational work &rarr;</a></p>
</div>
