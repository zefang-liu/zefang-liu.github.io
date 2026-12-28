---
layout: archive
title: "Sitemap"
permalink: /sitemap/
redirect_from:
  - /sitemap.html
author_profile: true
---

[XML sitemap]({{ '/sitemap.xml' | relative_url }})

## Pages

<ul>
  {% assign pages = site.data.navigation.main | concat: site.data.navigation.zh %}
  {% for link in pages %}
    <li><a href="{{ link.url | relative_url }}">{{ link.title }}</a></li>
  {% endfor %}
</ul>

{% for collection in site.collections %}
  {% if collection.output and collection.docs.size > 0 %}
<h2>{{ collection.label | capitalize }}</h2>
<ul>
  {% for item in collection.docs reversed %}
    <li><a href="{{ item.url | relative_url }}">{{ item.title | escape }}</a></li>
  {% endfor %}
</ul>
  {% endif %}
{% endfor %}
