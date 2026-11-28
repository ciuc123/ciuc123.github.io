---
layout: default
title: Posts
permalink: /posts/
redirect_from:
  - /posts/2024-06-10-hello-world/
---

<div class="posts-page">
    <h1 class="posts-title">Posts</h1>
    {%- include series-keys.html %}
    <section class="posts-series" aria-label="Series">
      <div class="posts-section-head">
        <p class="posts-section-label">Series</p>
        <a class="posts-section-more" href="{{ '/series/' | relative_url }}">All series →</a>
      </div>
      <div class="series-strip">
      {%- for key in series_keys %}
        {%- assign s = site.data.series[key] %}
        {%- assign parts = site.posts | where: "series", key | sort: "series_part" %}
        <a class="series-mini" href="{{ '/series/' | append: key | append: '/' | relative_url }}" title="{{ s.title | escape }}">
          <strong>{{ s.short | default: s.title }}</strong>
          <span>{% include series-span.html %}</span>
        </a>
      {%- endfor %}
      </div>
    </section>
    <p class="posts-section-label">All posts</p>
    <div class="posts-list">
      {% for post in site.posts %}
        <div class="post-item">
          <h2><a href="{{ post.url }}">{{ post.title }}</a></h2>
          {%- assign s = site.data.series[post.series] -%}
          {%- if s -%}{%- assign parts = site.posts | where: "series", post.series | sort: "series_part" -%}{%- endif %}
          <p class="post-date">{{ post.date | date: "%B %d, %Y" }}{% if s %}<a class="post-series" href="{{ '/series/' | append: post.series | append: '/' | relative_url }}" title="Series: {{ s.title | escape }}"><span class="post-series__label">Series</span> {{ s.short | default: s.title }} · Part {{ post.series_part }} of {{ parts.size }}</a>{% endif %}</p>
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
