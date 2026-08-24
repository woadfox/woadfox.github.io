---
layout: page
title: poems
permalink: /poems/
---

<ul class="listing">
{%- for poem in site.poems reversed %}
  <li><a href="{{ poem.url | relative_url }}">{{ poem.title | escape }}</a></li>
{%- endfor %}
</ul>
