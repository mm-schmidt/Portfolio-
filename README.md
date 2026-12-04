# Morgen Schmidt Portfolio

A responsive portfolio recreation with home, work, about, contact, and project detail views. The artwork gallery opens images in a full-screen viewer with previous/next navigation. Portfolio imagery is loaded from the public Squarespace CDN; the navigation logo uses local white and black variants in `assets/`.

Each gallery artwork has a visible title below its thumbnail. To rename one, edit its `<figcaption>` in the gallery section of `index.html`; the same title appears in the enlarged viewer.

To preview locally, run a static HTTP server from the repository root, for example:

```sh
python3 -m http.server 4173
```
