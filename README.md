# Sessions & Lessons

Lupo's working diary of building with AI as a creative partner: four hand-built pages of sessions, field notes and experiments. A [HumanLup](https://humanlup.com) project.

**Status:** shipped. Live at https://sessions-and-lessons.vercel.app

> Learning to build with AI, *in public.*

<img src="docs/screenshots/home-1280.png" alt="The home page on a laptop: the Sessions & Lessons title over the line We've been measuring the wrong thing" width="640">
<img src="docs/screenshots/home-390.png" alt="The same home page on a phone" width="200">

## Stack

- Static HTML, CSS and vanilla JS. No dependencies, no build step.
- **Type:** Noto Sans Display (main), Fraunces (editorial headings), Geist Mono (labels), Pixelify Sans (line-style, decorative), via Google Fonts
- **Color:** `oklch()` throughout, light-mode default with a persisted dark toggle
- Accessible by default: reduced-motion support, focus rings, semantic landmarks, alt text
- Hosted on Vercel. Every push to `main` goes live.

## Run it locally

Serve the folder and open it:

```bash
python3 -m http.server 4321
# Home  → http://localhost:4321/
# Notes → http://localhost:4321/notes.html
# add #ask to any URL to open the Ask AI panel
```

The Ask AI panel is a mockup for now: it opens, but it does not answer.

## Structure

```
.
├── index.html        Home: hero, three-unit overview, before/after SEO, about preview, Ask AI panel
├── about.html        The story + four operating beliefs
├── projects.html     The work: selected builds and how they turned out
├── notes.html        The garden: digital field notes
├── assets/
│   ├── css/app.css   Design tokens + components (oklch, light-first)
│   ├── js/app.js     Theme toggle, scroll reveal, modal, deep-links
│   └── img/          Brand marks, monochrome illustrations, share image (og.png)
└── docs/             The original design brief (design-card.md, tokens.json) and README screenshots
```

## Design direction

Thin clean linework, a real grid, monochrome restraint, referencing Rauno's Devouring Details, Pentagram, Brad Woods' garden, and IBM Design. Depth comes from hairlines, grids, and layering, never glow.

## Credits

Design & writing by **Lupo**: [@humanlup](https://x.com/humanlup) · [@_lupo](https://instagram.com/_lupo)
