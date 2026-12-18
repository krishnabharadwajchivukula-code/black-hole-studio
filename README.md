# Black Hole Simulator Studio

**[▶ Live demo](https://krishnabharadwajchivukula-code.github.io/black-hole-studio/)** · Real-time black hole visualizer running entirely in the browser (WebGL2, no dependencies).

[![Black hole simulator](screenshot.png)](https://krishnabharadwajchivukula-code.github.io/black-hole-studio/)

*Click the image to open the simulator.*

## Features
- GPU ray tracer: gravitational lensing, photon ring, Doppler beaming, spiral accretion disk, jets
- 30+ live controls, 7 presets, 6 palettes, scene export/import (JSON), HD screenshot
- 2D light-ray lab showing photon capture around a Schwarzschild hole
- Effective-potential and Kerr radii plots
- Mass catalog (Cygnus X-1 to TON 618) with computed physical metrics

## Tech
WebGL2, GLSL fragment shader, vanilla JavaScript, Canvas 2D. Single file, no build step.

## Run locally
Open `index.html` in a WebGL2-capable browser, or run `python -m http.server`.
