---
layout: page
title: 读书笔记
permalink: /reading-notes/
---

阅读中的摘记、思考与记录。

{% assign reading_posts = site.tags['reading-notes'] | sort: 'date' | reverse %}
<ul class="post-list">
  {% for post in reading_posts %}
  <li>
    <span class="post-meta">{{ post.date | date: "%Y-%m-%d" }}</span>
    <h2>
      <a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
    </h2>
  </li>
  {% endfor %}
</ul>
