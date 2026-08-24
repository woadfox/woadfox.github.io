---
layout: page
title: home
---

{% assign dated_projects = site.projects | where_exp: "p", "p.date" %}
{% assign recents = site.posts | concat: dated_projects | sort: "date" | reverse %}
{% assign shown = 5 %}
{% assign older_shown = 8 %}

## Recents

<ul class="listing">
{%- for item in recents limit: shown %}
  <li>[{{ item.date | date: "%Y-%m-%d" }}] <a href="{{ item.url | relative_url }}">{{ item.title | escape }}</a></li>
{%- endfor %}
</ul>

{% if recents.size > shown %}
<details class="older">
  <summary>Older</summary>
  <ul class="listing">
  {%- for item in recents offset: shown limit: older_shown %}
    <li>[{{ item.date | date: "%Y-%m-%d" }}] <a href="{{ item.url | relative_url }}">{{ item.title | escape }}</a></li>
  {%- endfor %}
  </ul>
</details>
{% endif %}