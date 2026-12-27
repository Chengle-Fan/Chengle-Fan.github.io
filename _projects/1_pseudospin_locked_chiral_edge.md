---
layout: research
title: Pseudospin-Locked Chiral Edge States and Photonic Routing
description: Microwave experiments on one-way edge waves, pseudospin multiplexing and a low-crosstalk waveguide crossing
img: assets/img/projects/gyromagnetic_phc/crossing.jpg
cover_class: crossing-panel
cover_sizes: "(max-width: 680px) 700px, 620px"
importance: 0
category: research
short_title: "Pseudospin-locked chiral edge states"
platform: "Microwave photonic crystals"
role: "Modeling, design, experiments & manuscript preparation"
status: "Under revision at Physical Review Letters"
summary: "We used photonic pseudospin to combine two microwave signals, separate them at a junction and route them through a low-crosstalk crossing."
---

At 11 GHz, a three-element antenna launched a wave to the right along an interface in our photonic crystal. When we reversed the antenna’s phase sequence, the field stayed near the source. The interface fixed the direction of travel. The source handedness determined whether we could launch the wave.

Kaizhou Shi and I share first authorship of this work in Prof. Zhen Gao’s group at SUSTech. I led the full-wave modeling and sample design, designed the routing devices and measurement setups, and participated in most of the transmission and near-field measurements. I wrote the manuscript and prepared the figures.

[Read the preprint on arXiv](https://arxiv.org/abs/2611.04827v2) · [Full author list]({{ '/publications/' | relative_url }}#fan2026pseudospin)

## How the interface selects a pseudospin

The electric-field phase winds clockwise or counterclockwise around each cluster of six yttrium iron garnet rods. These two senses of rotation define the photonic pseudospins. A helical edge carries opposite pseudospins in opposite directions. Our interface supports a single chiral edge mode that couples preferentially to one pseudospin.

{% assign figure_path = 'assets/img/projects/gyromagnetic_phc/concept.jpeg' %}
<div>
  <a href="{{ figure_path | relative_url }}" title="Open Figure 1 at full resolution" tabindex="-1">
    {% include figure.liquid path=figure_path alt="Schematics and dispersions for helical, chiral and pseudospin-locked chiral edges. The last column has one blue edge branch in the gap." class="img-fluid rounded" width="4426" height="2063" sizes="(max-width: 920px) 95vw, 864px" %}
  </a>
  <div class="caption"><a href="{{ figure_path | relative_url }}">Figure 1 ↗</a> &nbsp; The right column shows the selected pseudospin in blue. Red crosses mark the missing channel for the opposite pseudospin.</div>
</div>

Magnetic bias breaks time-reversal symmetry. At 2,200 Oe, our calculations showed that the dipolar and quadrupolar modes exchange order at different cluster radii for the two pseudospins. Between these transitions, only the pseudospin-down sector has a nonzero spin Chern number, giving (C<sub>+</sub>, C<sub>−</sub>) = (0, −1).

{% assign figure_path = 'assets/img/projects/gyromagnetic_phc/phases.jpg' %}
<div>
  <a href="{{ figure_path | relative_url }}" title="Open Figure 2 at full resolution" tabindex="-1">
    {% include figure.liquid path=figure_path alt="Six-rod unit cell, calculated phase diagram, two band inversions at the zone center and field patterns for the three phases." class="img-fluid rounded" width="4810" height="4226" sizes="(max-width: 920px) 95vw, 864px" %}
  </a>
  <div class="caption"><a href="{{ figure_path | relative_url }}">Figure 2 ↗</a> &nbsp; Along the dashed line in panel b, the gap closes and reopens twice. White arrows show the phase winding of each mode.</div>
</div>

## Measuring the one-way channel

We joined this phase to a conventional insulator with spin Chern numbers (0, 0). Within their common bulk bandgap, rightward transmission was about **20 dB** higher than leftward transmission. Fourier transforms of the measured near fields revealed a right-moving branch for pseudospin-down excitation (S−). We saw no guided branch for pseudospin-up excitation (S+).

{% assign figure_path = 'assets/img/projects/gyromagnetic_phc/interface.jpg' %}
<div>
  <a href="{{ figure_path | relative_url }}" title="Open Figure 3 at full resolution" tabindex="-1">
    {% include figure.liquid path=figure_path alt="Sample, calculated edge band, measured transmission and Fourier spectra. At 11 GHz the S− source launches a rightward wave that persists past aluminum defects." class="img-fluid rounded" width="4796" height="3859" sizes="(max-width: 920px) 95vw, 864px" %}
  </a>
  <div class="caption"><a href="{{ figure_path | relative_url }}">Figure 3 ↗</a> &nbsp; At 11 GHz, the field stays near the S+ source (g). The S− source launches a rightward wave (h) that persists after we replace several rods with aluminum pillars (i).</div>
</div>

## Combining and separating channels

In our Y-junction multiplexer, both input arms feed P3. Transmission to P3 exceeded leakage into the other arm by an average of **26 dB** for excitation at P1 and **28 dB** for excitation at P2. We rearranged the same three domains to build a demultiplexer. Driving P1 with S+ sent the signal mainly to P2, while S− sent it mainly to P3.

{% assign figure_path = 'assets/img/projects/gyromagnetic_phc/multiplexing.jpg' %}
<div>
  <a href="{{ figure_path | relative_url }}" title="Open Figure 4 at full resolution" tabindex="-1">
    {% include figure.liquid path=figure_path alt="Multiplexer and demultiplexer samples, simulated fields and measured port spectra. In the demultiplexer, opposite pseudospins follow different output arms." class="img-fluid rounded" width="5029" height="5670" sizes="(max-width: 920px) 95vw, 864px" %}
  </a>
  <div class="caption"><a href="{{ figure_path | relative_url }}">Figure 4 ↗</a> &nbsp; The multiplexer (top) and demultiplexer (bottom). Field maps are simulations. The spectra compare measurements (solid lines) with simulations (dashed lines).</div>
</div>

## Crossing two waveguides

Four crystal domains meet at the crossing. The horizontal path carries S+ from P1 to P3, and the diagonal path carries S− from P2 to P4. Turning into the other output arm requires a change of pseudospin. We measured average crosstalk of **−14.1 dB for P1** and **−15.8 dB for P2** over 11.0–11.5 GHz.

{% assign figure_path = 'assets/img/projects/gyromagnetic_phc/crossing.jpg' %}
<div>
  <a href="{{ figure_path | relative_url }}" title="Open Figure 5 at full resolution" tabindex="-1">
    {% include figure.liquid path=figure_path alt="Four-domain crossing. The two-input simulation shows intersecting paths. Separate measurements at 11 GHz show transmission from P1 to P3 and from P2 to P4." class="img-fluid rounded" width="4426" height="3441" sizes="(max-width: 920px) 95vw, 864px" %}
  </a>
  <div class="caption"><a href="{{ figure_path | relative_url }}">Figure 5 ↗</a> &nbsp; Panel b simulates both inputs together. Panels d and h show the measured fields for separate inputs, and panels f and j show the corresponding transmission spectra.</div>
</div>

Figures 1–5 are from our preprint, [*Observation of Pseudospin-Locked Chiral Edge Transport in Gyromagnetic Photonic Crystals*](https://arxiv.org/abs/2611.04827v2).
