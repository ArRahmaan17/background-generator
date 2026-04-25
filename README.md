# Background Generator (Svelte)
A simple background generator built with Svelte, inspired by the elegant gradients from Gradients.io. This project focuses on creating visually appealing backgrounds using HSL color manipulation and providing a user-friendly interface for generating and exporting CSS gradients.
## Features (MVP)

- **Anti-zonk color engine (HSL):** base hue with analogous offsets (`+25°` / `-25°`) and readability-friendly saturation/lightness ranges.
- **Dual mode generator:**
  - **Linear**: analogous `linear-gradient()` with default **135°**.
  - **Mesh illusion**: layered `radial-gradient()` with editable points + smoothness.
- **Typography-aware preview:** gradient headline text + glassmorphism card so you can judge readability.
- **Light + Dark preview panes:** preview the same background through **dark** and **light** UI chrome (toggle: split/light-only/dark-only).
- **Headline readability tweak:** the headline gradient is automatically adjusted per theme (light preview uses a darker “flipped” variant so it stays legible).
- **Editable stops:** tweak 3 color stops (and mesh X/Y points when in mesh mode).
- **Dev-ready output:**
  - Raw CSS: `background: ...;`
  - Tailwind arbitrary value: `bg-[...]`
  - Copy-to-clipboard buttons
- **Share + export:**
  - Share button copies the current URL (state is stored in the URL hash).
  - Export saves `background.txt` with both CSS + Tailwind strings.
- **Mobile UX:**
  - Controls become an **off-canvas** drawer (with backdrop + `Esc` to close).
  - Output is shown under the preview on mobile (so it doesn’t disappear into the drawer).
  - Mobile “Generate your gradient” card is collapsible.

## Dev

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Notes

- Main implementation lives in `src/App.svelte`.
- Entry uses Svelte 5 `mount()` in `src/main.js`.
