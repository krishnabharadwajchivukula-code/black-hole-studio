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

## How it works
Each pixel casts a ray from the camera. The ray is bent step by step with a Schwarzschild-style deflection term, and every crossing of the disk plane is shaded with temperature, Doppler beaming and spiral turbulence, then blended with transmittance. Rays that fall inside the horizon stay black, and the rest sample a procedural star field.

## Accuracy
This is a real-time visual simulator, not a research-grade solver. The 3D view uses an approximate light-bending model and a stylised disk. The 2D lab and the Kerr radii plots use the standard analytic formulas.

## Run locally
Open `index.html` in a WebGL2-capable browser, or run `python -m http.server`.
