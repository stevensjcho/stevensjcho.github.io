# stevensjcho.github.io

Hand-written HTML, served by GitHub Pages. No build step.

## Add a note

1. Copy `docs/template.html` to `docs/<name>.html` and fill it in.
2. Add a link to it in the list on `index.html`.
3. Commit and push.

## Preview locally

Links are root-relative (`/docs/...`), so serve the folder instead of opening the files directly:

    python3 -m http.server 8000

Then open http://localhost:8000/.
