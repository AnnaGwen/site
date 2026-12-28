---
layout: default
title: "Leaving Academia"
tagline: "Finding my footing off-campus"
date: 2025-07-09
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet">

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
    font-size: 0.9375rem; /* ~15px */
    color: #374151;
    line-height: 1.65;
  }

  a {
    color: #4c1d95;
    text-decoration: none;
  }

  a:hover {
    color: #2e1065;
    text-decoration: underline;
    text-underline-offset: 3px;
  }

  .post-container {
    max-width: 680px;
    margin: 0 auto;
    padding: 3rem 1.25rem 4rem;
    text-align: center;
  }

  .post-container h1 {
    margin: 0 0 0.35rem;
    font-size: 1.75rem;
    font-weight: 500;
    line-height: 1.25;
    color: #1f2937;
  }

  .post-tagline {
    margin: 0 0 0.25rem;
    font-style: italic;
    font-size: 0.875rem;
    color: #4b5563;
  }

  .post-date {
    margin: 0 0 2rem;
    font-size: 0.78rem;
    color: #6b7280;
  }

  .post-container p,
  .post-container ul,
  .post-container ol {
    font-size: 0.9375rem;
  }

  @media (max-width: 768px) {
    .post-container {
      padding: 2.25rem 1.25rem 3rem;
    }
  }
</style>

<div class="post-container" markdown="1">

# {{ page.title }}

<p class="post-tagline">{{ page.tagline }}</p>
<p class="post-date">{{ page.date | date: "%B %-d, %Y" }}</p>

This is your first blog post. Write in normal Markdown—headings, lists, links, and code blocks all work out of the box.

</div>
