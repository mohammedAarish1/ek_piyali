# Ek Piyali website

Static site: `index.html` + `media/scrub.mp4` (the scroll film). No build step.

## Run locally (VS Code)
1. Open this folder in VS Code.
2. Install the "Live Server" extension, right-click `index.html` -> "Open with Live Server".
   (Or in a terminal: `python3 -m http.server 8000` then open http://localhost:8000)
   Do not just double-click index.html: the video scrubbing needs a local server.

## Deploy free
- Netlify: drag-and-drop this whole folder at https://app.netlify.com/drop
- GitHub Pages: push the folder to a repo, then Settings -> Pages -> Deploy from branch (main, /root).

## Edit
- Copy, blends, address: edit the text in `index.html`.
- Colors: the `:root` variables at the top of the `<style>`.
- Caption timing: `data-a/b/c/d` on each `.cap` (scroll fractions 0-1).
