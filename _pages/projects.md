---
layout: page
title: Research
permalink: /projects/
description: Research in photonic structures and wave control, spanning electromagnetic modeling, device design, and experimental characterization.
nav: true
nav_order: 2
---

<div class="research-index">
{% assign sorted_projects = site.projects | where_exp: "project", "project.listed != false" | sort: 'importance' %}
{% for project in sorted_projects %}
<article class="research-row{% unless project.img %} research-row-text{% endunless %}">
  {% if project.img %}
  <a class="research-image" href="{{ project.url | relative_url }}" tabindex="-1" aria-hidden="true">{% assign image_stem = project.img | split: '.' | pop | join: '.' %}
        <picture{% if project.cover_class %} class="{{ project.cover_class }}"{% endif %}>
          {% if site.imagemagick.enabled %}
            <source type="image/webp" srcset="{{ image_stem | relative_url }}-480.webp 480w, {{ image_stem | relative_url }}-800.webp 800w{% if project.cover_sizes %}, {{ image_stem | relative_url }}-1400.webp 1400w{% endif %}" sizes="{{ project.cover_sizes | default: '(max-width: 680px) 90vw, 340px' }}">
          {% endif %}
          <img src="{{ project.img | relative_url }}" alt="" width="640" height="400" loading="lazy">
        </picture></a>
  {% endif %}
  <div class="research-row-copy">
    <p class="eyebrow">{{ project.platform }}</p>
    <h2><a href="{{ project.url | relative_url }}">{{ project.short_title }}</a></h2>
    <p>{{ project.summary }}</p>
    <p class="project-role">{{ project.role }}</p>
    <div class="research-row-footer"><span class="research-status">{{ project.status }}</span><a href="{{ project.url | relative_url }}" aria-label="Read about {{ project.short_title }}">Read project <span aria-hidden="true">↗</span></a></div>
  </div>
</article>
{% endfor %}
</div>
