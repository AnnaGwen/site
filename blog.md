---
layout: default
title: "Blog"
permalink: /blog/
---

<style>
  body {
    margin: 0;
    min-height: 100vh;
    background-color: #ffffff;
    background-image:
      linear-gradient(180deg, rgba(255, 255, 255, 0.80) 0%, rgba(255, 255, 255, 0.92) 100%),
      url("{{ '/assets/images/waves.jpg' | relative_url }}");
    background-size: cover;
    background-position: center;
    background-attachment: scroll;
    background-repeat: no-repeat;
    font-family: "Lora", Georgia, serif;
    font-size: 0.9375rem;
    color: #374151;
    line-height: 1.65;
  }

  .blog-header {
    margin-bottom: 2rem;
  }

  .blog-header h1 {
    margin: 0 0 0.3rem;
    font-size: 1.75rem;
    font-weight: 500;
    color: #1f2937;
  }

  .blog-intro {
    margin: 0;
    font-style: italic;
    font-size: 0.9rem;
    color: #4b5563;
  }

  .post-list {
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
  }

  .post-card {
    display: block;
    padding: 1.35rem 1.5rem;
    background: rgba(255, 255, 255, 0.72);
    border: 1px solid rgba(55, 65, 81, 0.12);
    border-radius: 6px;
    text-decoration: none;
    color: inherit;
    transition: transform 0.15s ease, border-color 0.15s ease, background-color 0.15s ease;
  }

  .post-card:hover {
    transform: translateY(-2px);
    background: rgba(255, 255, 255, 0.92);
    border-color: rgba(76, 29, 149, 0.3);
  }

  .post-card-date {
    margin: 0 0 0.3rem;
    font-size: 0.78rem;
    color: #6b7280;
  }

  .post-card-title {
    margin: 0 0 0.4rem;
    font-size: 1.2rem;
    font-weight: 500;
    color: #4c1d95;
  }

  .post-card:hover .post-card-title {
    color: #2e1065;
  }

  .post-card-desc {
    margin: 0;
    font-size: 0.9rem;
    color: #4b5563;
    line-height: 1.55;
  }
</style>

<div class="blog-header">
  <h1>{{ page.title }}</h1>
  <p class="blog-intro">Some little notes, essays, etc.</p>
</div>

<div class="post-list">
  {% for post in site.posts %}
    <a class="post-card" href="{{ post.url | relative_url }}">
      <p class="post-card-date">{{ post.date | date: "%B %-d, %Y" }}</p>
      <h2 class="post-card-title">{{ post.title }}</h2>
      {% if post.tagline %}
        <p class="post-card-desc">{{ post.tagline }}</p>
      {% elsif post.excerpt %}
        <p class="post-card-desc">{{ post.excerpt | strip_html | truncatewords: 28 }}</p>
      {% endif %}
    </a>
  {% endfor %}
</div>
