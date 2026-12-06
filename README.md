# Moonlit Shore

A moonlit beach you can look around in your browser. Waves roll in from the open sea and wash up the sand with lacy foam before sinking into the wet beach. Above, the moon lays a glittering path across the water under a starry sky.

This is just an easy demo of my personal interest and the feeling of seeing the world.

**Live:** https://helena-sc.github.io/moonlit-shore/

## Controls

- Drag to look around, scroll to zoom
- **Wind speed**, **Wave height** and **Lighting** sliders change the sea and the moonlight
- `F` toggles fullscreen, `Space` pauses

## How it works

- Three.js (bundled in `vendor/`, no build step) with custom GLSL shaders
- The sea is six layered Gerstner waves, plus per-pixel ripples that break the moonlight into glitter
- The ocean and the beach share one sand-height profile. The shallows turn see-through over the wet sand, and the foam rides the front edge of each wash.
- The sky mixes procedural stars with a starry photo (`huan-xiang-shi-xing-xi-bei-jing.jpg`), which loads in the background and fades in

## Run locally

The page uses ES modules, so serve it over HTTP instead of opening the file directly:

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```
