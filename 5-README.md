# Portfolio — The Room

My portfolio as a 3D room you can walk around. Every object in it is a project.

**Live:** https://portfolio-room-opal.vercel.app

## What it is

A single static page. The scene is Three.js; the furniture, the monitor, the whiteboard,
the phone screen and the sheet of paper in the desk drawer are drawn on canvases at
runtime, so there are no 3D models to load.

- **Monitor** — ClassFlow, a live quiz platform
- **Laptop** — Node E-Commerce API
- **Rack** — E-commerce API
- **Notebook** — MERN-Blog
- **Whiteboard** — Negm Courses, my YouTube channel
- **Shelf** — the stack I build with
- **Frame** — about me
- **Phone** — contact
- **Drawer** — the short CV, with the one-page PDF

Everything in the room is also readable without the 3D scene: "Read as a list" at the top
right shows the same sections and links as plain HTML.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | Page shell, and the full text of every station (the list view) |
| `style.css` | Styles for the overlays and the list view |
| `app.js` | The Three.js scene, the canvas textures and the panel UI |
| `cv.html` | Source of the CV PDF |
| `cv.pdf` | The one-page CV the drawer links to |
| `portrait.webp`, `portrait-room.jpg` | The portrait, in the frame and on the desk |
| `shots/` | Screenshots used on the project cards |
| `fonts/` | The display face |

## Run it locally

No build step, no dependencies:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Any static host. On Vercel: import this repo, framework preset **Other**, no build command,
output directory left at the root.
