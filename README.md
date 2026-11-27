# GA2MODEL · live demo

**[Open the demo →](https://hackatoneros.github.io/ga2model-demo/)** · **[Watch the video →](https://hackatoneros.github.io/ga2model-demo/video.html)**

GA2MODEL turns vendor General Arrangement drawings (PDF) into a reviewed 3D model (IFC4), with
every number traceable to the box of the drawing it was read from. Built in three days at
**IndesIAHack 2026** for the engineering challenge set by **Técnicas Reunidas**.

This repository only hosts the static demo: the viewer running in your browser on the
pipeline's precomputed outputs for every equipment item of the challenge dataset (columns,
vertical and horizontal vessels, tanks, pumps and compressors).

- Orbit each 3D model, colour it by confidence, open the drawing at the exact box a value came
  from, compare the drawing with the data sheet, and see what changed between revisions.
- Approve, correct, mark as wrong, undo and sign. Your decisions stay in your browser
  (**Reset** in the corner forgets them).
- The outputs were built with the rules only (no AI model), so anyone can rebuild them. A
  correction does not rebuild the 3D here; the full app does.

## How it works

`site/` is what `demo/build.py` writes in the project repository: the viewer's own pages, every
answer of its API saved as a file, and a service worker (`site/sw.js`) that answers the viewer's
calls and runs the review in the browser. A push to `main` deploys it to GitHub Pages
([.github/workflows/pages.yml](.github/workflows/pages.yml)).

Team: Adrián Hernández, Álvaro Pérez, Guillermo Ruiz de Azúa, Jorge Carnicero, Liam Esgueva.
