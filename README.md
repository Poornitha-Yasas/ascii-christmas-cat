# ASCII Christmas Cat

> A WebGL2-powered animated ASCII Christmas scene starring a blinking, mouse-tracking cat beside a glowing holiday tree.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![WebGL2](https://img.shields.io/badge/WebGL2-990000?style=flat-square&logo=webgl&logoColor=white)

---

## Overview

A cozy 24-second holiday vignette painted across layered offscreen canvases and converted in real time to colored ASCII art by a custom WebGL2 GLSL fragment shader. Soft bloom, directional edge glyphs, CRT scanlines, additive sparkle FX, and playful mouse/click interactions bring the festive cat to life.

## Features

- **WebGL2 ASCII Fragment Shader** — Maps scene luminance to a procedural monospace glyph atlas (` .,:;-=+*#%@`), applies Sobel-style edge detection (`|/-\`), and adds mipmapped glyph halos, bloom, and a subtle vignette.
- **24-Second Animated Story** — Traces the cat's silhouette, fills in the striped tabby, strings garland lights, radially reveals a snowy moonlit window, village houses, decorated tree, and gifts (with widescreen wreath and stockings), writes `Merry Christmas`, mews with floating hearts, and waves goodbye.
- **Additive Sparkle & Bubble FX** — A stacked transparent Canvas 2D overlay draws glowing trace sparks, twinkling tree lights, reveal flash, and animated `mew!` / `merry meowmas!` speech bubbles over subtle CSS scanlines.
- **Interactive Gaze & Ripples** — The cat's eyes smoothly track the mouse cursor (drifting back to idle wandering after `2.5s`), and every click emits an expanding ASCII scramble ripple (`01<>{}[]$&?!~^`) through the shader.
- **Pet-the-Cat Reaction** — Clicking directly on the cat once its eyes are open triggers a happy blink, a `mew!` speech bubble, and a burst of floating hearts.
- **URL Configuration Flags** — Supports `?t=<seconds>` to jump into the timeline, `?cell=<px>` to override ASCII cell width, and `?clean` to hide the bottom hint line.

## Controls & Interactions

| Input / Control | Action |
| :--- | :--- |
| `Mouse move` | Guides the cat's eye gaze across the scene in real time |
| `Click` anywhere | Emits an expanding ASCII glyph-scramble ripple wave across the shader |
| `Click the cat` (after eyes open) | Triggers a happy blink, `mew!` speech bubble, and floating pink hearts |
| `R` | Restarts the 24-second animation sequence from the beginning |
| `?t=<seconds>` / `?cell=<px>` / `?clean` | Jumps start time, overrides ASCII cell width, or hides the bottom hint |

## Project Structure

```text
ascii-christmas-cat/
├── index.html   # Stacked WebGL2 and FX canvases with keyboard hint line
├── style.css    # Centered black stage, CRT scanline overlay, and hint styling
├── script.js    # WebGL2 ASCII shader, procedural room/cat art, FX layer, and input
└── README.md    # Project documentation
```

## Getting Started

No build step or package installation required. *(Requires a WebGL2-capable browser.)*

1. **Open directly**: Open `index.html` in any modern browser.
2. **Via the [Playground](../../README.md) dashboard** (from the repository root): Run `node server.js` (or `start-playground.bat` on Windows) and open `http://localhost:8000/#ascii-christmas-cat`.
3. **Standalone local server** (from this folder):
   ```bash
   python -m http.server 8000
   ```

## Tech Stack

- **HTML5** — Dual stacked `<canvas>` elements (`#ascii` for WebGL2 output, `#glow` for additive FX & speech bubbles) and `<kbd>` hint markup
- **CSS3** — Full-viewport grid centering, `repeating-linear-gradient` CRT scanlines, and monospace hint styling
- **JavaScript (ES6+)** — WebGL2 API & GLSL ES 3.00 shaders, procedural texture glyph atlas, multi-layer offscreen Canvas 2D compositing, `requestAnimationFrame`, and `URLSearchParams`
