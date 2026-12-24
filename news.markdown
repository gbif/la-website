---
layout: default
title: News
description: News from the Living Atlases community and its data portals.
permalink: /news/
---

<div class="news-list">
{%- for post in site.posts %}
  {% include news-card.html post=post row=true %}
{%- endfor %}
</div>
