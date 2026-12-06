# Lumen Lotus

A lotus pond that blooms in real time: more than 600,000 glowing points on moonlit, rippling water, drawn by hand-written WebGL 2 shaders in one HTML file with no libraries.

<p>
  <a href="https://diablo-stha.github.io/lumen-lotus/"><img src="https://img.shields.io/badge/demo-live-f26aa6?style=flat-square" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/WebGL-2-990000?style=flat-square&logo=webgl&logoColor=white" alt="WebGL 2">
  <img src="https://img.shields.io/badge/dependencies-0-brightgreen?style=flat-square" alt="Zero dependencies">
  <img src="https://img.shields.io/badge/size-54%20KB-blue?style=flat-square" alt="54 KB, one HTML file">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square" alt="MIT license"></a>
</p>

**[▶ Live demo](https://diablo-stha.github.io/lumen-lotus/)**

<p align="center">
  <a href="https://diablo-stha.github.io/lumen-lotus/"><img src="assets/bloom.gif" alt="Pink lotus buds made of glowing particles above dark water; as the main bud opens into a full sacred lotus the camera tilts down and moves closer, beside a bud, a half-open lotus and floating lotus pads" width="360"></a>
</p>

If you like it, a ⭐ helps other people find it.

## Features

- **Real-time bloom.** The lotus opens ring by ring, outer petals first. Each petal starts at its own moment and eases open, so the flower unfolds instead of snapping. Its seed pod rises and the golden stamens spread around it. A half-open lotus, a tall bud and a spent seed pod complete the pond.
- **Built from particles.** Every petal, stamen, seed, stem and pad is made of points. The petal edges carry a silky, glowing fringe.
- **A living pond.** The water surface catches the moon and the light, carries rings that spread from each stem, and now and then from a falling drop. Floating pads ride the swell, dew beads glint on them, and everything above the water is mirrored in it with a gentle wobble.
- **Natural motion.** Tall stems sway like slow pendulums driven by several waves that never line up, petals breathe and flutter on their own phases, and the raised pad nods in the breeze. Nothing moves on a visible loop.
- **Live lighting.** Petals are lit as the camera moves, with light showing through when they're backlit, a soft rim glow on edges facing away from you, and a waxy sheen on the pads.
- **Four varieties.** Sacred lotus, white lotus, yellow lotus and an imagined Twilight bloom. Switching between them blends smoothly, and the background follows.
- **An atmospheric background.** A moon with its halo and broken reflection on the far water, mist along the horizon, blurred light orbs, fireflies and a glow (bloom) effect, all procedural.
- **Works with any input.** Mouse, touch and keyboard all work, and the page respects your system's reduced-motion setting.

## Controls

| Action | Mouse / touch | Keyboard |
| --- | --- | --- |
| Orbit the pond | Drag | |
| Zoom | Scroll / pinch | |
| Bloom or close | Bloom button | `B` |
| Switch variety | Colour swatches | `1` – `4` |
| Breeze strength | Breeze slider | |
| Toggle fireflies | Fireflies button | `F` |
| Pause | Pause button | `Space` |
| Hide the controls | Corner button | `H` (double-click or `Esc` to restore) |
| Capture a still | Camera button | |

## How it works

All of the geometry is computed on the GPU every frame. The CPU only uploads, once at startup, the parameters of each point (where it sits on its petal, pad or stem and a few random values) and a small float texture that describes every petal.

1. **Parametric petals.** Each lotus petal is a boat-shaped surface. Its centre line is a curve whose angle changes along its length, and the petal wraps around it in an arc, so it is cupped like a spoon, with a pointed tip, a keel along the back and soft ripples at the margin. Five rings of petals sit around the seed pod. Each ring has its own opening angle, and inner rings open later and stay more upright. The vertex shader blends every petal between its closed bud shape and its open shape, so the flower can open smoothly with no pre-baked animation.
2. **Lighting per point.** Surface normals come from finite differences of the same surface functions. With them the shader computes wrapped diffuse light, a specular highlight, rim light, moonlight and light passing through the petal.
3. **Water and reflection.** The pond surface is a height function made of a few long swells, rings around each stem and expanding drop ripples. The water points use its slope to catch glints of the moon. The solid particles are drawn a second time mirrored below the water line, dimmed with depth and wobbled by the ripples, which gives the reflection.
4. **Three render passes.** The reflection and then the solid points are drawn with depth testing as round discs. Glow points (petal fringe, water, dew, fireflies) are then added on top, with a depth-of-field blur that grows with distance from the focal plane.
5. **Post-processing.** The scene is rendered to a half-float framebuffer (16 bits per colour channel). A bright pass and separable Gaussian blurs at ½ and ¼ resolution produce the glow. A final pass composites the procedural background, applies soft highlight compression, a vignette and film grain.

## Run it locally

There's no build step. Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

Needs a browser with **WebGL 2**: current Chrome, Edge, Firefox or Safari.

## Project structure

```
index.html          the whole app: markup, styles, shaders and scripts
assets/bloom.gif    animation used in this README
assets/preview.jpg  still screenshot
assets/social.jpg   link preview image (1200×630)
```

## See also

[Lumen Lily](https://github.com/diablo-stha/lumen-lily), a bouquet of lilies that blooms in real time, built in the same style.

## License

[MIT](LICENSE)
