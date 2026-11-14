---
layout: page
title: Portfolio
permalink: /portfolio/
description: Selected research by Chengle Fan, connecting electromagnetic models, photonic structure design, and experimental evidence.
nav: true
nav_order: 2.5
---

<p class="eyebrow">Photonic structures · Wave control · Device design</p>

<p>I study how structure and the electromagnetic environment shape photonic modes and their propagation. These selected projects show how I connect physical models to device designs, compare simulations with measurements, and assess the constraints of a practical structure.</p>

<p>My work spans microwave experiments and terahertz numerical design. I am interested in extending this experience to reconfigurable nanophotonics, integrated photonics, and optical information processing.</p>

<p><a href="#chiral-transport">01 / Modeling to experiment</a> · <a href="#terahertz-design">02 / Design under constraints</a> · <a href="#cavity-transport">03 / Experimental collaboration</a></p>

<div class="research-index">
  <article class="research-row" id="chiral-transport" aria-labelledby="chiral-title">
    <figure style="margin: 0">
      <div class="research-image">
      <img src="{{ '/assets/img/projects/gyromagnetic_phc/concept.jpeg' | relative_url }}" alt="Conceptual comparison of helical, chiral, and pseudospin-locked chiral edge transport" width="640" height="400" loading="lazy">
      </div>
      <figcaption class="caption">Transport concepts and illustrative dispersion diagrams. Experimental results are reported in the linked preprint.</figcaption>
    </figure>
    <div class="research-row-copy">
      <p class="eyebrow">01 / Microwave photonic crystals</p>
      <h2 id="chiral-title">Pseudospin-selective chiral transport and routing</h2>
      <p><strong>Question.</strong> How can the internal structure of a photonic mode select which excitation couples to a one-way edge channel?</p>
      <p><strong>My contribution.</strong> I led full-wave modeling and sample design, characterized the topological phases, and designed the measurement configurations. I participated in most of the VNA transmission and near-field experiments, designed routing structures, and prepared the manuscript and figures.</p>
      <p><strong>Evidence.</strong> The study connects band and eigenfield calculations to microwave measurements, with approximately 20 dB directional transmission contrast in the bandgap. Multiplexing, demultiplexing, and waveguide-crossing designs extend the mechanism to routing functions.</p>
      <p class="project-role">First-listed co-first author · Modeling, design, experiments & manuscript preparation</p>
      <div class="research-row-footer">
        <a href="{{ '/projects/1_pseudospin_locked_chiral_edge/' | relative_url }}">Read project <span aria-hidden="true">↗</span></a>
        <a href="https://arxiv.org/abs/2611.04827">Read preprint <span aria-hidden="true">↗</span></a>
      </div>
    </div>
  </article>

  <article class="research-row" id="terahertz-design" aria-labelledby="terahertz-title">
    <figure style="margin: 0">
      <div class="research-image">
      <img src="{{ '/assets/img/projects/thz_valley/fabrication_tolerance.png' | relative_url }}" alt="Numerical band-edge and bandgap-overlap calculations as a function of hole-radius deviation" width="640" height="400" loading="lazy">
      </div>
      <figcaption class="caption">Numerical fabrication-tolerance study over hole-radius deviations of ±2.5 μm, equivalent to diameter deviations of ±5 μm. The shaded intervals show overlapping calculated bulk bandgaps.</figcaption>
    </figure>
    <div class="research-row-copy">
      <p class="eyebrow">02 / Terahertz photonic crystals · NTU</p>
      <h2 id="terahertz-title">From idealized models to a three-dimensional design</h2>
      <p><strong>Question.</strong> What changes when a Chern–valley interface is modeled as a finite three-dimensional structure?</p>
      <p><strong>My contribution.</strong> During my research visit with Prof. Baile Zhang, I developed 2D and 3D COMSOL models to evaluate overlapping bulk bandgaps and interface-localized modes. I assessed magnetic bias, fabrication tolerances, and finite air-layer effects while optimizing a magneto-optic slab geometry.</p>
      <p><strong>Evidence.</strong> Comparisons of bulk and supercell bands, eigenfield localization, and hole-radius scans document the design study. The work illustrates how I test simplified-model assumptions and account for geometric constraints; it remains a numerical investigation. Stability of the revised interface window, full-wave propagation, and valley selectivity remain to be assessed.</p>
      <p class="project-role">Numerical modeling & design optimization · January–April 2026</p>
      <div class="research-row-footer">
        <span class="research-status">Simulation and design study</span>
        <a href="{{ '/projects/3_thz_chiral_valley/' | relative_url }}">Explore the model comparisons <span aria-hidden="true">↗</span></a>
      </div>
    </div>
  </article>

  <article class="research-row" id="cavity-transport" aria-labelledby="cavity-title">
    <figure style="margin: 0">
      <div class="research-image">
      <img src="{{ '/assets/img/projects/cavity_transport/transport_schematic.png' | relative_url }}" alt="Conceptual sequence of edge transport, bulk-gap closure, and reversed pseudospin-to-direction correspondence as cavity height changes" width="640" height="400" loading="lazy">
      </div>
      <figcaption class="caption">Physical picture from the collaborative manuscript, Fig. 1(g–i). These panels are conceptual illustrations.</figcaption>
    </figure>
    <div class="research-row-copy">
      <p class="eyebrow">03 / Cavity-controlled microwave photonics</p>
      <h2 id="cavity-title">Experimental contributions to tunable edge transport</h2>
      <p><strong>Question.</strong> How can changing the surrounding cavity modify edge transport while retaining the in-plane lattice?</p>
      <p><strong>My contribution.</strong> I contributed to the experimental work, including measurement troubleshooting and checks of the cavity and probe configuration. My role focused on the experimental contribution within the collaborative study.</p>
      <p><strong>Evidence.</strong> The team compared measured spectra and near-field distributions across cavity configurations. Opposite propagation for the same source handedness was demonstrated at different operating frequencies in the two configurations. This work strengthened my understanding of how measurement conditions affect comparisons with a photonic model.</p>
      <p class="project-role">Co-author · Experimental contribution</p>
      <div class="research-row-footer">
        <a href="{{ '/projects/6_cavity_transport/' | relative_url }}">Read project <span aria-hidden="true">↗</span></a>
        <a href="https://arxiv.org/abs/2610.20343">Read preprint <span aria-hidden="true">↗</span></a>
      </div>
    </div>
  </article>
</div>

<div class="contact-strip">
  <div><h2>Research directions</h2><p>I am seeking Fall 2027 PhD opportunities in photonics and related fields, with interests in reconfigurable photonic structures and optical information processing.</p></div>
  <a href="{{ '/cv/' | relative_url }}">View my CV <span aria-hidden="true">↗</span></a>
</div>
