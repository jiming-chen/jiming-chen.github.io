---
date: '2026-12-18T12:00:00-05:00'
title: 'Silverline – A Film Camera for iPhone'
description: 'A personal camera and digital darkroom that simulates photographic film on the iPhone GPU.'
summary: 'A RAW camera and digital darkroom that simulates billions of light-sensitive film crystals on an iPhone.'
draft: false
hideMeta: true
showtoc: false
math: false
cover:
    image: "/projects/silverline/courtyard.jpg"
    alt: "Brick buildings surrounding a courtyard under a textured blue sky"
    relative: false
---

I like the look of film photography, especially the way different films handle colors, grain, and bright lights. I came across [AaronFilm](https://apps.apple.com/us/app/aaronfilm/id6834455803), Aaron Rasmussen’s iPhone camera app, which uses a physics-based approach to film emulation. I wanted to explore that idea with an interface of my own and a camera I could use as often as I liked, with multiple film stocks and no extra purchases for my personal workflow. Silverline is the result.

## From a RAW photo to a film scan

I built Silverline as a camera and digital darkroom in Swift and SwiftUI, with the simulation running on the iPhone GPU using Metal. The camera can save the sensor's Bayer RAW data, which records the light detected through a grid of tiny red, green, and blue filters. The app keeps the original file so I can try different film stocks on the same photo.

There are four main stages in the simulation.

1. **Expose the film.** The app approximates the incoming light at 16 wavelengths and models how it travels through the layers of film. Light can scatter or reflect off the film base, creating a glow around bright areas called halation.
2. **Develop the grains.** Silver halide crystals are the light-sensitive material in photographic film. Each simulated crystal has a size, position, and probability of activation. In Literal mode, Daybreak 200 evaluates 9.5 billion crystals, using a GPU implementation to make that work practical on a phone.
3. **Form the negative.** Nearby developed grains contribute to dye clouds, and local chemical inhibition influences how those clouds grow. The model estimates how much light the resulting negative absorbs at different wavelengths.
4. **Scan the negative.** A simulated scanner measures transmitted light. A stock-specific print curve converts its density to a positive image that can be exported as a HEIC, JPEG, or TIFF.

The film stocks use different parameters for sensitivity, grain, light scattering, and print color. Daybreak is my everyday daylight stock, inspired by Kodak Gold 200; Velvet is softer for portraits, Summit is more vivid for landscapes, Nightshift gives bright lights a warm glow, and Argent and Reportage are black-and-white stocks. Phase experiments with reversed color responses.

## Example photos

These are three photographs I took on my iPhone with Silverline. The first two show the saved camera previews. The courtyard shows a developed Daybreak 200 scan.

<div style="display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,190px),1fr)); align-items:start; gap:1rem; margin:1.5rem 0;">
  <figure style="margin:0;">
    <img src="/projects/silverline/flowers.jpg" alt="A bouquet of flowers in a vase on a dark table" width="360" height="480" loading="lazy" style="width:100%; height:auto; margin:0;">
    <figcaption>December 14, 8:59 PM · Indoor still life (capture preview)</figcaption>
  </figure>
  <figure style="margin:0;">
    <img src="/projects/silverline/winter.jpg" alt="An outdoor winter scene with snow, a paved path, and clouds over campus buildings" width="360" height="480" loading="lazy" style="width:100%; height:auto; margin:0;">
    <figcaption>December 16, 4:24 PM · Winter afternoon (capture preview)</figcaption>
  </figure>
  <figure style="margin:0;">
    <img src="/projects/silverline/courtyard.jpg" alt="A brick courtyard framed by a vivid blue sky filled with patterned white clouds" width="960" height="1440" loading="lazy" style="width:100%; height:auto; margin:0;">
    <figcaption>December 17, 1:20 PM · Sunny courtyard (Daybreak 200)</figcaption>
  </figure>
</div>

## What makes this interesting

Getting the simulation to look good was the hardest part. A model can produce believable grain and still get color wrong. Early versions sometimes made skin too red or made the sky shift from blue to purple as it got darker. I could trace the latter to how the print curve handled the red, green, and blue channels, and smoothing that curve made the colors much more consistent across different brightness levels.

I also experimented with a [public dataset of real Kodak Gold 200 negatives and digital RAW photos of the same scenes](https://github.com/DhaliwalX/gold200-dataset). I fitted the simulated negative on two scenes and reserved a third for evaluation. A more accurate negative model did not necessarily make a more convincing positive image, because the scanner and print conversion also affect the final look. Some fitted versions made the color worse on my phone, which led me to investigate the two stages separately.

This is a personal film-inspired model and an ongoing experiment in computational photography. The next challenge is to find more paired film and digital captures and better characterize how each stock responds to light.
