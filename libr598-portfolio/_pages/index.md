---
layout: archive
title: "Master of Library and Information Studies Portfolio"
permalink: /
author_profile: true
hide_author_bio: true
---

{% include base_path %}

## About

This portfolio brings together projects, coursework, experience, and skills that demonstrate progress toward the 10 [Program Learning Outcomes (PLOs)]({{ base_path }}/plos/).

I'm an information professional interested in participatory and community-oriented information work with an MLIS and MAS from the UBC School of Information (2024–2027). I hold a BSc in Computer Science from UBC Okanagan and previously worked as an undergraduate research assistant with the SpokenWeb Project (2019–2020). My research and career interests include data justice, community archives, digital preservation, infrastructures of solidarity and relationality, and their implications for community archive / library agency and sustainability. [Read more]({{ base_path }}/about/).

## Program Learning Outcomes (PLOs)

{% assign plos = site.portfolio | where: "portfolio_type", "plo" | sort: "plo_number" %}
{% assign featured_plos = plos | where: "featured", true %}

<div class="plo-posts plo-posts--grid home-plo-grid">
{% for post in featured_plos %}
{% include archive-single.html %}
{% endfor %}
</div>
