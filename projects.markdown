---
layout: page
title: projects
permalink: /projects/
---

<ul class="listing">
{%- for project in site.projects reversed %}
  <li>[{{ project.date | date: "%Y-%m-%d" }}] <a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a></li>
{%- endfor %}
</ul>
