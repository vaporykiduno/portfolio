# Portfolio — Max Moreau

My portfolio as a static website. Product designer: design systems, interface design, frontend and AI. Built from my Figma portfolio deck.

No build step, no dependencies. It is plain HTML and CSS.

## Structure

```
index.html        the whole site (HTML + CSS in one file)
assets/           images and CV (PDF)
  (no font files, see Fonts below)
```

## Run it locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8765
```

Then open <http://127.0.0.1:8765/>.

## Deploy

Hosted on Netlify. Build command: none. Publish directory: the repository root.

## Fonts

- Body text: **Figtree** and small italic labels: **Newsreader**, both from Google Fonts (open source).
- Headings are drawn as inline SVG outlines of a licensed typeface (Self Modern). No commercial font files are shipped with the site or stored in the repository working tree.

## Content

Text and images come from my portfolio deck. Screens from Compass use sample data. © 2026 Max Moreau. All rights reserved.
