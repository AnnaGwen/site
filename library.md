---
layout: default
title: "Library"
tagline: "A running collection of stuff I've read, watched, or bookmarked and thought were worth sharing."
permalink: /library/
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet">

<style>
  html, body {
    overflow-x: hidden;
  }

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
    max-width: 820px;
    margin: 0 auto;
    padding: 3rem 1.25rem 4rem;
    text-align: left;
  }

  .post-container h1 {
    margin: 0 0 0.35rem;
    font-size: 1.75rem;
    font-weight: 500;
    line-height: 1.25;
    color: #1f2937;
  }

  .post-container h2 {
    margin: 2.25rem 0 0.75rem;
    font-size: 1.15rem;
    font-weight: 500;
    color: #1f2937;
    border-bottom: 1px solid rgba(55, 65, 81, 0.12);
    padding-bottom: 0.35rem;
  }

  .post-tagline {
    margin: 0 0 1.75rem;
    font-style: italic;
    font-size: 0.875rem;
    color: #4b5563;
  }

  .post-container p {
    font-size: 0.9375rem;
  }

  .library-list {
    list-style: none;
    padding: 0;
    margin: 0;
  }

  .library-item {
    margin-bottom: 1rem;
  }

  .library-title {
    font-weight: 500;
    color: #1f2937;
  }

  .library-meta {
    font-size: 0.85rem;
    color: #6b7280;
  }

  .library-note {
    margin: 0.2rem 0 0;
    font-size: 0.88rem;
    color: #4b5563;
    font-style: italic;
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


## Currently Reading

<ul class="library-list">
  <li class="library-item">
    <span class="library-title">whistler</span> <span class="library-meta">— Ann Patchett (2026)</span>
  <!--  <p class="library-note">Short note or one-liner about why you picked it up.</p> -->
  </li>
</ul>

## Books

<ul class="library-list">
  <li class="library-item">
    <a class="library-title" href="https://example.com" target="_blank" rel="noopener">Tous les hommes sont mortels</a> <span class="library-meta">— Simone de Beauvoir (1946)</span>
    <p class="library-note">I read this book early in the year (2026), but it stuck with me so much I'm ordering it first. It asks the question about what it means to be human, and where immortality would lead a person.</p>

  </li>
  <li class="library-item">
    <span class="library-title">Small Game</span> <span class="library-meta">— Blair Braverman (2022)</span>
  </li>

  </li>
  <li class="library-item">
    <span class="library-title">Into the Wild</span> <span class="library-meta">— Jon Krakauer (1996)</span>
  </li>

  </li>
  <li class="library-item">
    <span class="library-title">Moi qui n'ai connu les hommes (I Who Have Never Known Men) </span> <span class="library-meta">— Jacqueline Harpman (1995)</span>
  </li>

  </li>
  <li class="library-item">
    <span class="library-title">Rebecca</span> <span class="library-meta">— Daphne du Maurier (1938)</span>
  </li>

  </li>
  <li class="library-item">
    <span class="library-title">My Brilliant Friend</span> <span class="library-meta">— Elena Ferrante (2011)</span>
  </li>

  </li>
  <li class="library-item">
    <span class="library-title">Yesteryear</span> <span class="library-meta">— Caro Claire Burke (2026)</span>
  </li>

</ul>

## Essays & Papers

<ul class="library-list">
  <li class="library-item">
    <a class="library-title" href="https://www.bloomberg.com/graphics/2026-opinion-finland-is-ready-russia-arctic/" target="_blank" rel="noopener">Finland Is Ready for Russia. Is Anyone Else?</a> <span class="library-meta">— Bloomberg / Liam Denning (2026)</span>
    <!--
    <p class="library-note">Optional quick thought.</p>
    -->
  </li>
</ul>

</div>
