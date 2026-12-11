---
layout: archive
title: "Featured PLOs"
permalink: /
author_profile: true
---

{% include base_path %}

{% assign plos = site.portfolio | where: "portfolio_type", "plo" | sort: "plo_number" %}
{% assign featured_plos = plos | where: "featured", true %}
{% for post in featured_plos %}
{% include archive-single.html %}
{% endfor %}
