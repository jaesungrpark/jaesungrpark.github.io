---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
sitemap: false
---

<ul>
  <li><a href="{{ '/' | relative_url }}">Home</a></li>
  {% for item in site.data.navigation.main %}
    <li><a href="{{ item.url | relative_url }}">{{ item.title | escape }}</a></li>
  {% endfor %}
</ul>
