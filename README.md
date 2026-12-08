# CursorFX | Interactive Glow Buttons

A small frontend UI experiment featuring cursor-reactive glowing button borders and text. The glow follows the pointer and its hue changes with horizontal pointer position. Pressing a button expands the glow.

## Visual preview

![CursorFX animated hover demonstration](screenshots/cursor-demo.gif)

### Interaction states

| Default | Cursor hover |
| --- | --- |
| ![Default button appearance](screenshots/default.webp) | ![Cursor-reactive glow](screenshots/hover.webp) |

The screenshots and animated preview were captured from the supplied browser screen recording.

## Features

- Pointer tracking with CSS custom properties
- Dynamic color and radial-gradient lighting
- Active-state glow expansion
- Three responsive demo buttons
- Keyboard focus indicator and reduced-motion support

## Tech stack

HTML5, CSS3 and vanilla JavaScript. No dependencies or build process.

## Try it locally

Download or clone the repository, then open `index.html` in a modern browser. Move the pointer over the buttons and press one to see the effect. The buttons are visual interaction demos, not navigation links.

## Structure

- `index.html` — button markup
- `style.css` — gradients, glow and layout
- `script.js` — pointer coordinate tracking
- `preview/glow-effect.svg` — illustrated interaction states
- `screenshots/` — recorded interaction previews

## Status and credits

The original supplied UI has been retained with small improvements to baseline text contrast, focus styling, touch behavior and spacing. JavaScript syntax and isolated pointer-coordinate tests passed. The supplied desktop recording demonstrates pointer-reactive glow. Comprehensive browser and accessibility testing remains pending. Original source attribution and redistribution license have not been verified; credit any tutorial or third-party source before publishing.
