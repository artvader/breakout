# Breakout

A modern, single-file Breakout game built with vanilla HTML5 Canvas and JavaScript.

## Play

Open [`index.html`](index.html) in any browser, or play online at the [GitHub Pages demo](https://artvader.github.io/breakout/) (enable Pages in repo settings).

## Controls

| Key | Action |
|-----|--------|
| `←` / `→` or `A` / `D` | Move paddle |
| `Space` | Launch ball / Start game |
| `P` / `Esc` | Pause / Resume |
| Touch / drag | Move paddle (mobile) |

## Features

- Smooth 60 FPS canvas rendering with `requestAnimationFrame`
- Particle explosions on brick/ball/paddle hits
- Screen shake on impacts
- 6 brick rows with gradient colors & progressive scoring (70→20 pts)
- Progressive difficulty: ball speeds up each level
- Realistic paddle physics: hit position controls bounce angle
- Lives system with visual indicators
- Score, level, and lives HUD
- Clean modern UI with dark/light mode support (respects `prefers-color-scheme`)
- Mobile touch/drag support
- Keyboard accessible
- Respects `prefers-reduced-motion`
- Zero dependencies, single file (~24 KB)

## Screenshot

![Breakout gameplay](https://github.com/artvader/breakout/raw/main/screenshot.png)

## Development

Just open `index.html` — no build step, no server required.

```bash
# Optional: serve locally
npx serve .
```

## License

MIT