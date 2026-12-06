---
layout: page
title: lab bench
permalink: /lab/
nav: true
nav_order: 4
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

<p class="pf-lead">Before I analysed sequencing data I made the plates, did the staining and read the results. That is why I can tell when a pipeline's output is biologically implausible rather than merely unexpected. Every photograph on this page is my own, taken during my training placements; the diagrams and instrument drawings are mine too.</p>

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
<span class="pf-kicker">Shrimpex Biotech Services, Chennai &middot; May 2024</span>
<h2>Molecular biology</h2>
<p>Shrimpex is a Chennai molecular biology company: it manufactures nucleic-acid extraction and viral transport kits, and runs primer synthesis and DNA sequencing as a service. That is a useful place to learn, because the work is the groundwork that every sequencing experiment rests on, done to a standard that paying customers check.</p>
<p>This is where I learned to produce the kind of sample I now receive as a FASTQ file.</p>
</div>

<h3>The bench I worked at</h3>

<div class="pf-figscroll">
<svg class="pf-svg" viewBox="0 0 760 210" role="img" aria-labelledby="inT inD" style="max-width:760px">
  <title id="inT">The three instruments used in this work</title>
  <desc id="inD">Line illustrations of a benchtop microcentrifuge with its rotor and tube positions, a microvolume spectrophotometer with its hinged arm and sample pedestal, and a real-time PCR instrument with a sample block and a screen showing an amplification curve. Drawings, not photographs.</desc>
  <g>
    <title>Benchtop microcentrifuge</title>
    <path d="M36,62 L24,26 A70,16 0 0 1 168,22 L186,56" class="ins-line" fill="none" stroke-width="2"/>
    <ellipse cx="105" cy="26" rx="72" ry="15" class="ins-fill-soft" stroke-width="2"/>
    <path d="M34,66 h142 a8,8 0 0 1 8,8 v62 a10,10 0 0 1 -10,10 h-138 a10,10 0 0 1 -10,-10 v-62 a8,8 0 0 1 8,-8 z" class="ins-fill" stroke-width="2"/>
    <ellipse cx="105" cy="66" rx="71" ry="15" class="ins-fill-soft" stroke-width="2"/>
    <ellipse cx="105" cy="66" rx="52" ry="11" class="ins-rotor" stroke-width="1.5"/>
    <ellipse cx="65" cy="66" rx="5" ry="3.4" class="ins-tube"/>
    <ellipse cx="81" cy="68" rx="5" ry="3.4" class="ins-tube"/>
    <ellipse cx="97" cy="68" rx="5" ry="3.4" class="ins-tube"/>
    <ellipse cx="113" cy="68" rx="5" ry="3.4" class="ins-tube"/>
    <ellipse cx="129" cy="68" rx="5" ry="3.4" class="ins-tube"/>
    <ellipse cx="145" cy="66" rx="5" ry="3.4" class="ins-tube"/>
    <rect x="122" y="98" width="52" height="24" rx="3" class="ins-screen" stroke-width="1.5"/>
    <line x1="130" y1="107" x2="158" y2="107" class="ins-line" stroke-width="2"/>
    <line x1="130" y1="114" x2="146" y2="114" class="ins-line" stroke-width="2"/>
    <circle cx="54" cy="110" r="9" class="ins-fill-soft" stroke-width="1.5"/>
    <line x1="54" y1="110" x2="54" y2="103" class="ins-line" stroke-width="2"/>
    <text x="105" y="168" text-anchor="middle" class="ink" font-size="12" font-weight="600">Benchtop microcentrifuge</text>
    <text x="105" y="185" text-anchor="middle" class="muted" font-size="10.5">drives the lysate through the column</text>
    <text x="105" y="199" text-anchor="middle" class="muted" font-size="10.5">at a set RCF</text>
  </g>
  <g>
    <title>Microvolume spectrophotometer (NanoDrop type)</title>
    <path d="M311,68 v-34 a10,10 0 0 1 10,-10 h40 a10,10 0 0 1 10,10 v10" class="ins-fill" stroke-width="2" fill="none"/>
    <rect x="309" y="20" width="66" height="22" rx="7" class="ins-fill" stroke-width="2"/>
    <path d="M291,70 h120 a10,10 0 0 1 10,10 v52 a10,10 0 0 1 -10,10 h-120 a10,10 0 0 1 -10,-10 v-52 a10,10 0 0 1 10,-10 z" class="ins-fill" stroke-width="2"/>
    <rect x="333" y="60" width="18" height="12" rx="2" class="ins-fill-soft" stroke-width="1.5"/>
    <path d="M342,46 c6,8 9,11 9,15 a9,9 0 0 1 -18,0 c0,-4 3,-7 9,-15 z" class="ins-drop"/>
    <text x="363" y="56" class="muted" font-size="10">1 µl</text>
    <rect x="299" y="84" width="104" height="44" rx="3" class="ins-screen" stroke-width="1.5"/>
    <path d="M307,120 C325,120 327,94 341,94 C355,94 359,116 375,118 L395,119" class="ins-trace" fill="none" stroke-width="2"/>
    <text x="351" y="140" text-anchor="middle" class="muted" font-size="9">A260 peak</text>
    <text x="351" y="168" text-anchor="middle" class="ink" font-size="12" font-weight="600">Microvolume spectrophotometer</text>
    <text x="351" y="185" text-anchor="middle" class="muted" font-size="10.5">concentration and purity from</text>
    <text x="351" y="199" text-anchor="middle" class="muted" font-size="10.5">a single microlitre</text>
  </g>
  <g>
    <title>Real-time PCR instrument</title>
    <path d="M538,30 h150 a10,10 0 0 1 10,10 v96 a10,10 0 0 1 -10,10 h-150 a10,10 0 0 1 -10,-10 v-96 a10,10 0 0 1 10,-10 z" class="ins-fill" stroke-width="2"/>
    <rect x="548" y="42" width="92" height="56" rx="3" class="ins-screen" stroke-width="1.5"/>
    <line x1="554" y1="80" x2="634" y2="80" class="ins-grid" stroke-width="1" stroke-dasharray="3 3"/>
    <path d="M554,92 C578,92 582,90 590,74 C598,58 608,52 634,51" class="ins-trace" fill="none" stroke-width="2"/>
    <circle cx="586" cy="80" r="3.2" class="ins-dot"/>
    <text x="594" y="112" text-anchor="middle" class="muted" font-size="9">fluorescence vs cycle</text>
    <rect x="650" y="46" width="40" height="86" rx="4" class="ins-fill-soft" stroke-width="1.5"/>
    <circle cx="660" cy="56" r="3.4" class="ins-tube"/>
    <circle cx="670" cy="56" r="3.4" class="ins-tube"/>
    <circle cx="680" cy="56" r="3.4" class="ins-tube"/>
    <circle cx="660" cy="72" r="3.4" class="ins-tube"/>
    <circle cx="670" cy="72" r="3.4" class="ins-tube"/>
    <circle cx="680" cy="72" r="3.4" class="ins-tube"/>
    <circle cx="660" cy="88" r="3.4" class="ins-tube"/>
    <circle cx="670" cy="88" r="3.4" class="ins-tube"/>
    <circle cx="680" cy="88" r="3.4" class="ins-tube"/>
    <circle cx="660" cy="104" r="3.4" class="ins-tube"/>
    <circle cx="670" cy="104" r="3.4" class="ins-tube"/>
    <circle cx="680" cy="104" r="3.4" class="ins-tube"/>
    <circle cx="660" cy="120" r="3.4" class="ins-tube"/>
    <circle cx="670" cy="120" r="3.4" class="ins-tube"/>
    <circle cx="680" cy="120" r="3.4" class="ins-tube"/>
    <text x="670" y="144" text-anchor="middle" class="muted" font-size="9">block</text>
    <text x="614" y="168" text-anchor="middle" class="ink" font-size="12" font-weight="600">Real-time PCR instrument</text>
    <text x="614" y="185" text-anchor="middle" class="muted" font-size="10.5">cycles the plate and reads</text>
    <text x="614" y="199" text-anchor="middle" class="muted" font-size="10.5">fluorescence every cycle</text>
  </g>
</svg>
</div>

<p class="pf-note">Drawings, not photographs: I have no photographs from this placement, so rather than pass off someone else's instrument as mine, these are illustrations of the three machines the work ran on.</p>

### Extracting nucleic acid, and what the centrifuge is doing

The method I used was the **silica spin column**. The principle is that nucleic acid binds to a silica membrane when the salt concentration is high and alcohol is present, while protein and most other contaminants do not. Once it is stuck there you can wash it, and then release it into clean buffer.

```mermaid
flowchart TD
    A["Sample"] --> B["Lyse<br/>chaotropic salt buffer breaks cells open<br/>and denatures nucleases"]
    B --> C["Add ethanol<br/>sets up the binding conditions"]
    C --> D["Load onto the silica column<br/>and SPIN: nucleic acid binds the membrane,<br/>the rest goes through"]
    D --> E["Wash 1, then wash 2<br/>SPIN each time: salts and protein wash off,<br/>nucleic acid stays bound"]
    E --> F["Dry spin<br/>removes residual ethanol"]
    F --> G["Elute in low-salt buffer<br/>SPIN: nucleic acid releases into a clean tube"]
    G --> H["Quantify and check purity<br/>NanoDrop"]
```

Every step with SPIN in it is a benchtop microcentrifuge run, and that is what the centrifuge is for here: not to pellet anything, but to drive liquid through the membrane under controlled force.

<div class="pf-figscroll">
<svg class="pf-svg" viewBox="0 0 520 250" role="img" aria-labelledby="scT scD" style="max-width:520px">
  <title id="scT">What a spin column does in a centrifuge</title>
  <desc id="scD">Two states of a silica spin column seated in a collection tube. Before the spin, the lysate sits above the membrane and the collection tube is empty. After the spin, the liquid has been driven through, the nucleic acid is held on the membrane, and the waste has collected in the tube below. Illustrative schematic.</desc>

  <!-- panel A: loaded -->
  <g>
    <title>Before the spin: lysate loaded above the membrane</title>
    <path d="M50,60 V150 L80,185 L110,150 V60" fill="none" class="tube" stroke-width="1.5"/>
    <rect x="56" y="30" width="48" height="85" rx="2" fill="none" class="tube" stroke-width="1.5"/>
    <rect x="52" y="26" width="56" height="7" rx="2" fill="none" class="tube" stroke-width="1.5"/>
    <rect x="58" y="46" width="44" height="64" class="liquid"/>
    <line x1="56" y1="112" x2="104" y2="112" class="membrane" stroke-width="3"/>
    <text x="80" y="208" text-anchor="middle" class="ink" font-size="11" font-weight="600">Before the spin</text>
    <text x="80" y="223" text-anchor="middle" class="muted" font-size="10">lysate above the membrane</text>
  </g>

  <!-- arrow -->
  <g>
    <line x1="150" y1="105" x2="268" y2="105" class="grid" stroke-width="1.5"/>
    <path d="M268,105 l-8,-4 v8 Z" class="arrowhead"/>
    <text x="209" y="96" text-anchor="middle" class="ink" font-size="11" font-weight="600">spin</text>
    <text x="209" y="122" text-anchor="middle" class="muted" font-size="10">benchtop centrifuge,</text>
    <text x="209" y="135" text-anchor="middle" class="muted" font-size="10">~1 min at a set RCF</text>
  </g>

  <!-- panel B: after the spin -->
  <g>
    <title>After the spin: nucleic acid bound to the membrane, waste in the collection tube</title>
    <path d="M310,60 V150 L340,185 L370,150 V60" fill="none" class="tube" stroke-width="1.5"/>
    <rect x="316" y="30" width="48" height="85" rx="2" fill="none" class="tube" stroke-width="1.5"/>
    <rect x="312" y="26" width="56" height="7" rx="2" fill="none" class="tube" stroke-width="1.5"/>
    <line x1="316" y1="112" x2="364" y2="112" class="membrane-bound" stroke-width="4"/>
    <path d="M313,152 L340,183 L367,152 Z" class="waste"/>
    <line x1="366" y1="112" x2="412" y2="86" class="grid" stroke-width="1"/>
    <text x="416" y="83" class="ink" font-size="10">nucleic acid held here</text>
    <text x="416" y="96" class="muted" font-size="10">on the silica membrane</text>
    <line x1="356" y1="168" x2="412" y2="150" class="grid" stroke-width="1"/>
    <text x="416" y="147" class="muted" font-size="10">waste flow-through</text>
    <text x="340" y="208" text-anchor="middle" class="ink" font-size="11" font-weight="600">After the spin</text>
    <text x="340" y="223" text-anchor="middle" class="muted" font-size="10">liquid driven through, DNA retained</text>
  </g>
</svg>
</div>

<div class="pf-callout">
<h4><i class="fa-solid fa-scale-balanced"></i> Three things about a centrifuge that only the bench teaches you</h4>
<ul>
<li><strong>Balance it.</strong> Tubes go in opposite each other, matched by mass, not by eye. An unbalanced rotor at speed damages the instrument and can throw the lid.</li>
<li><strong>RCF, not RPM.</strong> A protocol that says 12,000 &times; <em>g</em> means relative centrifugal force. The RPM that produces it depends on the rotor radius, so the same RPM on a different machine is a different force. Converting it is part of reading a protocol properly.</li>
<li><strong>The dry spin matters.</strong> Skip it and residual ethanol is carried into the eluate, where it inhibits the downstream reaction. The failure shows up much later, in the PCR, which is exactly the kind of error that is hard to trace backwards.</li>
</ul>
</div>

### Checking what came out: NanoDrop

A yield number alone does not tell you whether a sample is usable. The spectrophotometer gives two ratios that do.

<div class="pf-table-wrap">
<table class="pf-table">
<thead><tr><th>Measurement</th><th>What it tells you</th><th>What you want</th><th>If it is low</th></tr></thead>
<tbody>
<tr><td><strong>A260</strong></td><td>Nucleic acid concentration</td><td>Enough for the downstream reaction</td><td>Concentrate, or re-extract from more material</td></tr>
<tr><td><strong>A260/A280</strong></td><td>Protein carry-over</td><td>~1.8 for DNA, ~2.0 for RNA</td><td>Protein is present: the lysis or binding step did not work cleanly</td></tr>
<tr><td><strong>A260/A230</strong></td><td>Salt, ethanol and chaotrope carry-over</td><td>roughly 2.0&ndash;2.2</td><td>Buffer carried over: usually a wash or dry-spin problem, and a common cause of inhibited PCR</td></tr>
</tbody>
</table>
</div>

<p class="pf-note">This is the habit I value most from that month. A number that looks fine on its own can still be a bad sample, and the cheapest place to catch that is at the bench, not three weeks later in a sequencing run.</p>

### RT-qPCR with SYBR Green

Reverse transcription turns RNA into cDNA; quantitative PCR then amplifies it while measuring fluorescence every cycle, so you watch the reaction happen instead of only looking at the end point. The chemistry I worked with was **SYBR Green**, a dye that fluoresces when it binds double-stranded DNA.

<div class="pf-figscroll">
<svg class="pf-svg" viewBox="0 0 720 300" role="img" aria-labelledby="qT qD" style="max-width:720px">
  <title id="qT">How a SYBR Green RT-qPCR run works</title>
  <desc id="qD">Three schematic panels. First, the thermal profile: a reverse-transcription hold at 50 degrees, polymerase activation at 95, then forty two-step cycles between 95 and 60 degrees. Second, amplification curves for high, medium and low template, each crossing a fluorescence threshold at a different cycle, which is the Cq. Third, a melt curve, where one sharp peak means a single specific product and an extra low-temperature peak means primer-dimer. Illustrative schematics, not measured data.</desc>
  <text x="58" y="26" class="ink" font-size="11.5" font-weight="600">1 · Thermal profile</text>
  <line class="grid" x1="58" y1="172.0" x2="226" y2="172.0" stroke-width="1"/>
  <text x="52" y="175.5" text-anchor="end" class="muted" font-size="10">50</text>
  <line class="grid" x1="58" y1="148.0" x2="226" y2="148.0" stroke-width="1"/>
  <text x="52" y="151.5" text-anchor="end" class="muted" font-size="10">60</text>
  <line class="grid" x1="58" y1="64.0" x2="226" y2="64.0" stroke-width="1"/>
  <text x="52" y="67.5" text-anchor="end" class="muted" font-size="10">95</text>
  <path d="M58.0,172.0 L88.0,172.0 L88.0,64.0 L106.0,64.0 L106.0,148.0 L132.0,148.0 L132.0,64.0 L142.0,64.0 L142.0,148.0 L168.0,148.0 L168.0,64.0 L178.0,64.0 L178.0,148.0 L204.0,148.0 L204.0,64.0 L214.0,64.0 L226.0,64.0" fill="none" class="line-s1" stroke-width="2" stroke-linejoin="round"/>
  <text x="60" y="186.0" class="muted" font-size="9.5">RT 50 °C</text>
  <text x="94" y="57.0" class="muted" font-size="9.5">95 °C hot start</text>
  <text x="166" y="162.0" class="muted" font-size="9.5">× 40 cycles</text>
  <line x1="58" y1="196" x2="226" y2="196" class="grid" stroke-width="1.5"/>
  <text x="142" y="230" text-anchor="middle" class="muted" font-size="10.5">time →</text>
  <text x="18" y="124" text-anchor="middle" class="muted" font-size="10.5" transform="rotate(-90 18 124)">temperature (°C)</text>
  <text x="290" y="26" class="ink" font-size="11.5" font-weight="600">2 · Amplification and Cq</text>
  <line class="grid" x1="290" y1="196.0" x2="458" y2="196.0" stroke-width="1"/>
  <line class="grid" x1="290" y1="124.0" x2="458" y2="124.0" stroke-width="1"/>
  <line class="grid" x1="290" y1="52.0" x2="458" y2="52.0" stroke-width="1"/>
  <line x1="290" y1="178.7" x2="458" y2="178.7" class="grid" stroke-width="1.5" stroke-dasharray="4 3"/>
  <text x="458" y="173.7" text-anchor="end" class="muted" font-size="9.5">threshold</text>
  <g><title>high template</title><path d="M290.0,196.0 L294.2,196.0 L298.4,195.9 L302.6,195.9 L306.8,195.9 L311.0,195.8 L315.2,195.6 L319.4,195.3 L323.6,194.8 L327.8,194.0 L332.0,192.6 L336.2,190.4 L340.4,186.7 L344.6,181.0 L348.8,172.4 L353.0,160.2 L357.2,144.7 L361.4,126.9 L365.6,109.1 L369.8,93.5 L374.0,81.4 L378.2,72.8 L382.4,67.0 L386.6,63.4 L390.8,61.1 L395.0,59.8 L399.2,59.0 L403.4,58.5 L407.6,58.2 L411.8,58.0 L416.0,57.9 L420.2,57.8 L424.4,57.8 L428.6,57.8 L432.8,57.8 L437.0,57.8 L441.2,57.8 L445.4,57.8 L449.6,57.8 L453.8,57.8 L458.0,57.8" fill="none" class="ord-3" stroke-width="2" stroke-linecap="round"/></g>
  <circle cx="345.9" cy="178.7" r="4" class="ord-3-f" stroke="var(--global-bg-color)" stroke-width="2"/>
  <g><title>medium</title><path d="M290.0,196.0 L294.2,196.0 L298.4,196.0 L302.6,196.0 L306.8,196.0 L311.0,196.0 L315.2,196.0 L319.4,196.0 L323.6,195.9 L327.8,195.9 L332.0,195.9 L336.2,195.8 L340.4,195.6 L344.6,195.3 L348.8,194.8 L353.0,194.0 L357.2,192.6 L361.4,190.4 L365.6,186.7 L369.8,181.0 L374.0,172.4 L378.2,160.2 L382.4,144.7 L386.6,126.9 L390.8,109.1 L395.0,93.5 L399.2,81.4 L403.4,72.8 L407.6,67.0 L411.8,63.4 L416.0,61.1 L420.2,59.8 L424.4,59.0 L428.6,58.5 L432.8,58.2 L437.0,58.0 L441.2,57.9 L445.4,57.8 L449.6,57.8 L453.8,57.8 L458.0,57.8" fill="none" class="ord-2" stroke-width="2" stroke-linecap="round"/></g>
  <circle cx="371.1" cy="178.7" r="4" class="ord-2-f" stroke="var(--global-bg-color)" stroke-width="2"/>
  <g><title>low</title><path d="M290.0,196.0 L294.2,196.0 L298.4,196.0 L302.6,196.0 L306.8,196.0 L311.0,196.0 L315.2,196.0 L319.4,196.0 L323.6,196.0 L327.8,196.0 L332.0,196.0 L336.2,196.0 L340.4,196.0 L344.6,196.0 L348.8,195.9 L353.0,195.9 L357.2,195.9 L361.4,195.8 L365.6,195.6 L369.8,195.3 L374.0,194.8 L378.2,194.0 L382.4,192.6 L386.6,190.4 L390.8,186.7 L395.0,181.0 L399.2,172.4 L403.4,160.2 L407.6,144.7 L411.8,126.9 L416.0,109.1 L420.2,93.5 L424.4,81.4 L428.6,72.8 L432.8,67.0 L437.0,63.4 L441.2,61.1 L445.4,59.8 L449.6,59.0 L453.8,58.5 L458.0,58.2" fill="none" class="ord-1" stroke-width="2" stroke-linecap="round"/></g>
  <circle cx="396.3" cy="178.7" r="4" class="ord-1-f" stroke="var(--global-bg-color)" stroke-width="2"/>
  <g font-size="9.5">
    <line x1="290" y1="38" x2="303" y2="38" class="ord-3" stroke-width="2"/><text x="308" y="41.5" class="muted">high</text>
    <line x1="346" y1="38" x2="359" y2="38" class="ord-2" stroke-width="2"/><text x="364" y="41.5" class="muted">medium</text>
    <line x1="402" y1="38" x2="415" y2="38" class="ord-1" stroke-width="2"/><text x="420" y="41.5" class="muted">low</text>
  </g>
  <line x1="290" y1="196" x2="458" y2="196" class="grid" stroke-width="1.5"/>
  <text x="374" y="230" text-anchor="middle" class="muted" font-size="10.5">cycle number</text>
  <text x="250" y="124" text-anchor="middle" class="muted" font-size="10.5" transform="rotate(-90 250 124)">fluorescence</text>
  <text x="290.0" y="212" text-anchor="middle" class="muted" font-size="10">0</text>
  <text x="374.0" y="212" text-anchor="middle" class="muted" font-size="10">20</text>
  <text x="458.0" y="212" text-anchor="middle" class="muted" font-size="10">40</text>
  <text x="522" y="26" class="ink" font-size="11.5" font-weight="600">3 · Melt curve check</text>
  <line class="grid" x1="522" y1="196.0" x2="690" y2="196.0" stroke-width="1"/>
  <g><title>one specific product</title><path d="M522.0,196.0 L524.8,196.0 L527.6,196.0 L530.4,196.0 L533.2,196.0 L536.0,196.0 L538.8,196.0 L541.6,196.0 L544.4,196.0 L547.2,196.0 L550.0,196.0 L552.8,196.0 L555.6,196.0 L558.4,196.0 L561.2,196.0 L564.0,196.0 L566.8,196.0 L569.6,196.0 L572.4,196.0 L575.2,196.0 L578.0,196.0 L580.8,196.0 L583.6,196.0 L586.4,196.0 L589.2,195.9 L592.0,195.6 L594.8,195.0 L597.6,193.5 L600.4,190.2 L603.2,183.9 L606.0,173.2 L608.8,156.9 L611.6,135.3 L614.4,110.6 L617.2,87.0 L620.0,69.8 L622.8,63.5 L625.6,69.8 L628.4,87.0 L631.2,110.6 L634.0,135.3 L636.8,156.9 L639.6,173.2 L642.4,183.9 L645.2,190.2 L648.0,193.5 L650.8,195.0 L653.6,195.6 L656.4,195.9 L659.2,196.0 L662.0,196.0 L664.8,196.0 L667.6,196.0 L670.4,196.0 L673.2,196.0 L676.0,196.0 L678.8,196.0 L681.6,196.0 L684.4,196.0 L687.2,196.0 L690.0,196.0" fill="none" class="line-s1" stroke-width="2" stroke-linecap="round"/></g>
  <g><title>primer-dimer present</title><path d="M522.0,196.0 L524.8,196.0 L527.6,196.0 L530.4,196.0 L533.2,196.0 L536.0,195.9 L538.8,195.7 L541.6,195.3 L544.4,194.1 L547.2,191.6 L550.0,187.0 L552.8,179.5 L555.6,168.8 L558.4,155.8 L561.2,143.0 L564.0,133.3 L566.8,129.8 L569.6,133.3 L572.4,143.0 L575.2,155.8 L578.0,168.8 L580.8,179.5 L583.6,187.0 L586.4,191.6 L589.2,194.0 L592.0,195.0 L594.8,195.1 L597.6,194.2 L600.4,192.1 L603.2,187.8 L606.0,180.6 L608.8,169.7 L611.6,155.1 L614.4,138.5 L617.2,122.6 L620.0,111.0 L622.8,106.7 L625.6,111.0 L628.4,122.6 L631.2,138.5 L634.0,155.1 L636.8,169.7 L639.6,180.6 L642.4,187.8 L645.2,192.1 L648.0,194.3 L650.8,195.3 L653.6,195.8 L656.4,195.9 L659.2,196.0 L662.0,196.0 L664.8,196.0 L667.6,196.0 L670.4,196.0 L673.2,196.0 L676.0,196.0 L678.8,196.0 L681.6,196.0 L684.4,196.0 L687.2,196.0 L690.0,196.0" fill="none" class="line-s2" stroke-width="2" stroke-linecap="round"/></g>
  <line x1="522" y1="196" x2="690" y2="196" class="grid" stroke-width="1.5"/>
  <text x="606" y="230" text-anchor="middle" class="muted" font-size="10.5">temperature (°C)</text>
  <text x="482" y="124" text-anchor="middle" class="muted" font-size="10.5" transform="rotate(-90 482 124)">−dF/dT</text>
  <text x="522.0" y="212" text-anchor="middle" class="muted" font-size="10">65</text>
  <text x="606.0" y="212" text-anchor="middle" class="muted" font-size="10">80</text>
  <text x="690.0" y="212" text-anchor="middle" class="muted" font-size="10">95</text>
  <g font-size="9.5">
    <line x1="522" y1="38" x2="536" y2="38" class="line-s1" stroke-width="2"/><text x="541" y="41.5" class="muted">clean</text>
    <line x1="590" y1="38" x2="604" y2="38" class="line-s2" stroke-width="2"/><text x="609" y="41.5" class="muted">primer-dimer</text>
  </g>
</svg>
</div>

<p class="pf-note">Illustrative schematics of how the assay behaves, not measured data from a run.</p>

<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <h4><i class="fa-solid fa-chart-line"></i> Why Cq is the measurement</h4>
    <p>The cycle at which fluorescence crosses the threshold is the quantification cycle. More starting template means the curve crosses earlier, so Cq is the number that carries the answer. The height of the plateau does not: it reflects reagent exhaustion, not how much you started with.</p>
  </div>
  <div class="pf-card">
    <h4><i class="fa-solid fa-triangle-exclamation"></i> Why SYBR Green needs a melt curve</h4>
    <p>SYBR Green binds <em>any</em> double-stranded DNA, so it reports primer-dimers and mis-priming just as happily as your target. Melting the product afterwards and watching where fluorescence drops tells you whether you amplified one thing: a single sharp peak is clean, an extra low-temperature peak is an artefact. A probe-based assay gets specificity from the probe; with SYBR you have to earn it.</p>
  </div>
</div>

### Primer optimisation, and preparing samples for Sanger sequencing

Because Shrimpex synthesises primers and offers sequencing, I also worked on the two steps either side of the reaction.

<div class="pf-grid pf-grid-2">
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-sliders"></i></span>
    <h3>Getting a primer pair to work</h3>
    <p>A primer pair that looks correct on paper can still fail. Annealing temperature is the first thing to move, because too low invites non-specific products and too high gives no product at all. Primer concentration, template amount and magnesium are the other handles.</p>
    <div class="pf-evidence">With SYBR Green the melt curve is the readout for whether an optimisation worked: a clean single peak means the pair is specific at that temperature.</div>
  </div>
  <div class="pf-card">
    <span class="pf-icon"><i class="fa-solid fa-align-left"></i></span>
    <h3>Preparing for Sanger sequencing</h3>
    <p>Confirming the PCR product is a single clean band, cleaning it up to remove leftover primers and nucleotides that would otherwise compete in the sequencing reaction, quantifying it, and submitting it at the right concentration with the right primer.</p>
    <div class="pf-evidence">Sanger is still the method that settles an argument about a single locus, and it is the check behind many next-generation results.</div>
  </div>
</div>

<div class="pf-callout">
<h4><i class="fa-solid fa-arrow-right-arrow-left"></i> Why this month still matters to me</h4>
<p>Every pipeline I write begins with a FASTQ file, and that file is only as good as the extraction behind it. Having done the extraction, I read a quality report differently: a low A260/A230 at the bench and a strange duplication profile in FastQC three weeks later are often the same problem, seen from two ends. That is the part of my training I would not want to have skipped.</p>
</div>

<div class="pf-section" id="avigen">
<span class="pf-kicker">Avigen Biotech, Chennai &middot; Feb&ndash;Mar 2024</span>
<h2>Antimicrobial resistance</h2>
<p>My M.Sc. industrial thesis placement: culturing and plating, UV spectrophotometry, and minimum inhibitory concentration studies. This work sits alongside my <a href="{{ '/projects/mrsa-synergy/' | relative_url }}">MRSA synergy dissertation</a>, and it is what turned antimicrobial resistance into the thread running through my career.</p>
</div>

<p class="pf-small"><a href="{{ '/work/' | relative_url }}">See how this training shows up in my computational work &rarr;</a></p>
