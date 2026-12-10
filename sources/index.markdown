---
layout: page
title: sources
order: 5
---

{% include_relative styles-local.html %}
{% include_relative scripts-local.html %}
{% include styles/styles-common.css.html %}

<div class="section-header"><h4 data-i18n="src.heading">Sources</h4></div>

<div id="sources-cards"></div>

<div id="source-works-panel" class="source-works-hidden">
  <div id="source-works-header"></div>
  {% include collection-search/controls.html %}
  <div id="list"></div>
</div>
