# Developer Portfolio

A single-page personal portfolio built with vanilla HTML, CSS, and JavaScript — no frameworks, no build step. Open `index.html` directly in a browser.

## Design approach

Rather than the typical dark-mode-with-green-terminal look (already used for the GitHub profile README), this site leans into a **system status / monitoring dashboard** aesthetic — status panels, terminal-style window chrome on project cards, and a live "status readout" in the hero that mimics what a server health check might show. Display type is Space Grotesk, body text is Inter for readability, and JetBrains Mono is reserved for labels, stats, and anything that reads as data.

## Features

- Animated typing status line in the hero that cycles through real status phrases
- Scroll-triggered reveal animations for each section (via `IntersectionObserver`)
- Animated skill bars that fill in only once they scroll into view
- Fully responsive — collapses gracefully on mobile, nav links hide under 640px
- Respects `prefers-reduced-motion` for users who've turned off animations at the OS level
- No external JS dependencies — everything is plain DOM APIs

## Structure

```
portfolio/
└── index.html   # everything — HTML, CSS, and JS in one file
```

Kept as a single file deliberately: it's a static personal site with no build pipeline, so splitting into separate `.css`/`.js` files would add complexity without adding value at this scale.

## Sections

1. **Hero** — name, one-line pitch, live status panel
2. **Selected work** — project cards styled like terminal windows, each linking to its GitHub repo
3. **Skills** — grouped by category (Frontend / Backend / Tools) with animated progress bars
4. **About** — short bio plus a quick-facts panel
5. **Contact** — direct email and GitHub links

## Customizing

- Update the `phrases` array in the `<script>` block to change the typing status line.
- Project cards are plain HTML blocks in the `#work` section — duplicate a `.project-card` block to add a new one.
- Color tokens are defined as CSS custom properties at the top of the `<style>` block (`--bg`, `--accent`, etc.) — change them once and the whole page updates.

## Browser support

Built with modern CSS (custom properties, `clamp()`, `backdrop-filter`) and `IntersectionObserver`. Works in all current versions of Chrome, Firefox, Safari, and Edge.
