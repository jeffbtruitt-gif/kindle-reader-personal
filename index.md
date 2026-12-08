---
layout: default
title: Home
---
{% assign all_dated = site.pages | where: "type", "dated" | sort: "date" | reverse %}{% assign newest = all_dated | first %}
<h1>{{ site.title | escape }}</h1>
<p class="meta">Last updated: {% if newest %}{{ newest.date | date: "%B %-d, %Y" }}{% else %}{{ site.time | date: "%B %-d, %Y" }}{% endif %}</p>
<div class="list">{% for s in site.data.sections %}{% if s.parent %}{% continue %}{% endif %}<a href="{{ site.baseurl }}/{{ s.folder }}/">{{ s.title | escape }}</a>{% endfor %}</div>
