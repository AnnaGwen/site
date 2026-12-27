---
layout: default
title: Home
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet">

<style>
  /* Hide the shared header/footer on Home if you want the pure centered-screenshot look */
  header,
  footer {
    display: none;
  }

  body {
    margin: 0;
    min-height: 100vh;
    background-image:
      linear-gradient(180deg, rgba(255, 255, 255, 0.25) 0%, rgba(255, 255, 255, 0.35) 100%),
      url("https://images.unsplash.com/photo-YOUR-DIRECT-ID?auto=format&fit=crop&w=1600&q=80");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    background-repeat: no-repeat;
    font-family: "Lora", Georgia, serif;
  }

  .hero-center {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 2rem 1.25rem;
  }

  .hero-tagline {
    margin: 0 0 0.65rem;
    font-style: italic;
    font-size: clamp(1rem, 2vw, 1.25rem);
    color: #374151;
    letter-spacing: 0.01em;
  }

  .hero-nav {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .hero-nav a {
    color: #374151;
    text-decoration: none;
    font-size: clamp(0.95rem, 1.8vw, 1.1rem);
  }

  .hero-nav a:hover {
    color: #4c1d95;
    text-decoration: underline;
    text-underline-offset: 3px;
  }
</style>

<div class="hero-center">
  <p class="hero-tagline">ocean conservation // former astrophysicist</p>
  <nav class="hero-nav" aria-label="Home navigation">
    <a href="{{ '/' | relative_url }}">home</a>
    <a href="{{ '/about/' | relative_url }}">about</a>
    <a href="{{ '/blog/' | relative_url }}">blog</a>
    <a href="{{ '/library/' | relative_url }}">library</a>
  </nav>
</div>
