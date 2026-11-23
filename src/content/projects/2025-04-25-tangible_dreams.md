---
title: 'Tangible Dreams'
subtitle: 'Interactive neural network installation'
date: 2025-04-25 11:21:29
description: "Exploring Visual Worlds Through Physical Neural Networks"
featured_image: '/images/posts/tangible_dreams/exhibition/exhibition_004.jpg'
---

<img class="responsive-image" style="height:auto;" src="/images/posts/tangible_dreams/exhibition/exhibition_004-1360.webp" srcset="/images/posts/tangible_dreams/exhibition/exhibition_004-680.webp 680w, /images/posts/tangible_dreams/exhibition/exhibition_004-1360.webp 1360w" sizes="(min-width: 2000px) 90vw, (min-width: 1220px) 70vw, (min-width: 1024px) 80vw, (min-width: 768px) 90vw, 100vw" width="1360" height="903" fetchpriority="high" alt="Tangible Dreams interactive art installation at MIT Stata Center">

*Tangible Dreams* is an interactive art installation where visitors physically interact with a neural network — plugging cables, turning knobs, and flipping switches to generate colorful visuals in real time.

Funded by the <a href="https://arts.mit.edu/camit/funding/" target="_blank" rel="noopener noreferrer">Council for the Arts at MIT (CAMIT)</a>, it was exhibited in August 2025 at MIT's Stata Center.

**See the patterns visitors created below!**

<p style="text-align:center; margin:1.5em 0;">
  <a href="/images/posts/tangible_dreams/tangible_dreams_flyer.pdf" target="_blank" rel="noopener noreferrer" class="btn">Flyer</a>
  <a href="/images/posts/tangible_dreams/poster_BAT.pdf" target="_blank" rel="noopener noreferrer" class="btn">Poster</a>
</p>

### The Idea

I first explored interactive evolution in <a href="/project/cppnworld">CPPNWorld</a>, breeding visual worlds on a screen. But clicking felt distant. I wanted to *feel* the process and shape the system with my hands.

### How It Works

The visuals come from a <a href="https://link.springer.com/content/pdf/10.1007/s10710-007-9028-8.pdf" target="_blank" rel="noopener noreferrer">CPPN</a>: a small network that maps pixel coordinates to colors by composing simple functions (sine, cosine, gaussian).

<figure class="image-pair-figure">
  <div class="image-pair-equal-height">
  <img src="/images/projects/cppnworld/cppn2.png" loading="lazy" decoding="async" alt="Generating an image from a CPPN">
  <img src="/images/projects/cppnworld/cppn.png" loading="lazy" decoding="async" alt="CPPN computational graph diagram">
  </div>
<br>
  <p class="caption">A CPPN maps each pixel's (x, y) coordinates through composed functions to produce a color.</p>
</figure>

In *Tangible Dreams*, each piece of that network becomes something you can touch. Plug a cable between two boxes and you've added a connection. Turn a knob and you've changed the connection's strength. Flip a switch and you've swapped out the function. The image on the wall transforms instantly.

<iframe style="display:block; margin:2em auto 10px; max-width:100%; height:auto; aspect-ratio:16 / 9;" loading="lazy" width="560" height="315" src="https://www.youtube.com/embed/Cy-_3Mp53cI?si=2Mm0s5J-B1_CbNVW" title="Tangible Dreams demo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<p class="caption">A first prototype with a MIDI controller</p>

### The Hardware

Each node in the network is a physical box. Cables between boxes are connections; knobs control weights and biases; switches select activation functions. The boxes send their state to a computer, which renders the image in real time.

<img class="image" style="height:auto;" src="/images/posts/tangible_dreams/tangible_dreams_setup.png" width="2000" height="1125" loading="lazy" decoding="async" alt="Tangible Dreams hardware setup diagram">
<p class="caption">Players turn knobs and reconnect cables to shape the neural network and generate new patterns.</p>
