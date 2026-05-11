# Cat's Cradle

An interactive neon string art experience that uses your webcam and both hands to weave glowing laser beams between your fingertips — in real time.

![aesthetic: dark midnight blue background, neon cyan/magenta/yellow strings connecting two hands](https://img.shields.io/badge/aesthetic-neon%20futuristic-00ffdc?style=flat-square) ![no build step](https://img.shields.io/badge/setup-open%20in%20browser-blueviolet?style=flat-square)

---

## Demo

Hold both hands up to your camera. Neon strings instantly connect your left and right fingertips. Pull your hands apart to stretch them taut; bring fingertips together to trigger a particle explosion.

## Features

- **Real-time hand tracking** — MediaPipe Hands detects both hands simultaneously at camera framerate
- **Laser-beam strings** — each of the 5 finger pairs gets its own color (yellow, cyan, magenta, orange, blue); rendered in 3 passes (diffuse glow → mid core → bright spine)
- **Elastic physics** — strings are thick and wobbly when hands are close (slack), thin and straight when pulled apart (taut); hue shifts as tension increases
- **Particle explosions** — 50-particle radial burst fires every time opposite fingertips collide
- **Glowing skeleton** — every finger joint renders as a color-coded neon dot with `shadowBlur` glow
- **Ghost silhouette** — the camera feed shows through at very low opacity so you can see your hands in the dark
- **CRT scanline overlay** — horizontal line texture for a retro-futuristic look
- **Radial vignette** — dark edge falloff for depth

## Usage

No install, no build step.

```
1. Clone or download this repo
2. Open index.html in Chrome or Firefox
3. Allow camera access when prompted
4. Show both hands and start weaving
```

> Works best with good lighting and a plain background.

## Tech Stack

| Library | Purpose |
|---|---|
| [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands) | 21-landmark hand tracking via webcam |
| [p5.js](https://p5js.org) | Animation loop and canvas management |
| Canvas 2D API | Glow effects (`shadowBlur`), gradients, composite ops |

Everything is loaded from CDN — the single `index.html` file is the entire app.

## Browser Support

Chrome and Firefox (desktop). Requires a webcam and a browser that supports the MediaPipe WASM runtime.

## License

MIT
