---
layout: default
title: Posts
permalink: /posts/
redirect_from:
  - /posts/2024-06-10-hello-world/
---

<div class="posts-page">
    <h1 class="posts-title">Posts</h1>
    <div class="posts-list">
      {% for post in site.posts %}
        <div class="post-item">
          <h2><a href="{{ post.url }}">{{ post.title }}</a></h2>
          {%- assign s = site.data.series[post.series] -%}
          {%- if s -%}{%- assign parts = site.posts | where: "series", post.series | sort: "series_part" -%}{%- endif %}
          <p class="post-date">{{ post.date | date: "%B %d, %Y" }}{% if s %}<span class="post-series"><span class="post-series__label">Series</span> {{ s.short | default: s.title }} · Part {{ post.series_part }} of {{ parts.size }}</span>{% endif %}</p>
          <p class="post-excerpt">{{ post.excerpt | strip_html | truncate: 150 }}</p>
          <div class="post-actions">
            <a href="{{ post.url }}" class="read-more">Read More</a>
            {%- if s and post.series_part > 1 %}
            <a href="{{ parts.first.url }}" class="read-series" title="Series: {{ s.title }}">Start with part 1 of the series →</a>
            {%- endif %}
          </div>
        </div>
      {% endfor %}
    </div>
</div>
