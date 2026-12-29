---
layout: default
title: "About Me"
permalink: /about/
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
      url("{{ '/assets/images/heather_1.jpg' | relative_url }}");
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
    margin: 2rem 0 0.6rem;
    font-size: 1.2rem;
    font-weight: 500;
    color: #1f2937;
  }

  .post-tagline {
    margin: 0 0 1.75rem;
    font-style: italic;
    font-size: 0.875rem;
    color: #4b5563;
  }

  .post-header-img {
    display: block;
    width: 100%;
    max-height: 360px;
    object-fit: cover;
    border-radius: 6px;
    margin: 0 0 2rem;
  }

  .post-container p,
  .post-container ul,
  .post-container ol {
    font-size: 0.9375rem;
  }

  .post-figure {
    margin: 1.75rem 0;
  }

  .post-figure img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 4px;
  }

  .post-figure figcaption {
    margin-top: 0.45rem;
    font-size: 0.82rem;
    font-style: italic;
    color: #6b7280;
  }

  .post-wrap-img {
    float: right;
    width: 280px;
    max-width: 45%;
    margin: 0.25rem 0 1rem 1.25rem;
    border-radius: 4px;
    height: auto;
  }

  .post-wrap-figure {
    float: right;
    width: 280px;
    max-width: 45%;
    margin: 0.25rem 0 1rem 1.25rem;
  }

  .post-wrap-figure img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 4px;
  }

  .post-wrap-figure figcaption {
    margin-top: 0.4rem;
    font-size: 0.82rem;
    font-style: italic;
    color: #6b7280;
    line-height: 1.4;
  }

  .post-wrap-figure--left,
  .post-wrap-img--left {
    float: left;
    margin: 0.25rem 1.25rem 1rem 0;
  }

  @media (max-width: 600px) {
    .post-wrap-img,
    .post-wrap-img--left,
    .post-wrap-figure,
    .post-wrap-figure--left {
      float: none;
      display: block;
      width: 100%;
      max-width: 100%;
      margin: 1.25rem 0;
    }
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

<figure class="post-wrap-figure post-wrap-figure--left">
  <img src="{{ '/assets/images/about/profile_photo.jpg' | relative_url }}" alt="Portrait photo">
  <figcaption>Best regards from sunny Glencoe!</figcaption>
</figure>

Hi, I'm Anna! 

I live in the wild mountains and temperate rainforests of British Columbia (in a condo). I like to be outside when it isn't raining, and also when it is. In the summer I hike, in the winter I snowboard, and year-round I surf.

Today I work in ocean conservation, but my research background is in astrophysics. I write about both, and also other things.

<div style="clear: both;"></div>


## Links & Contact

* [LinkedIn](www.linkedin.com/in/annaghughes)
* [Bluesky](https://bsky.app/profile/annaghughes.bsky.social)
* [Email](mailto:anna@annagwenhughes.com)

</div>
