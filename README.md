# Keepsake Photo Booth

## Run it in VS Code
1. File > Open Folder, and pick this `photobooth` folder.
2. Install the "Live Server" extension (by Ritwick Dey).
3. Right-click `index.html` > Open with Live Server.
4. Allow camera access when the browser asks.

No extension? In the VS Code terminal run `python3 -m http.server 8000`
(on Windows, `python -m http.server 8000`), then open http://localhost:8000

Do not double-click `index.html`: the camera cut-out cannot load its files that way.

## Put it online
Upload the whole folder to a static host with HTTPS (Netlify, Vercel, GitHub Pages).
The camera only works on HTTPS or localhost.

## Files
- `index.html`: the whole app (layout, styles and code)
- `booth-inside.jpg`, `cut-closed.webp`, `cut-open.webp`: booth pictures
- `leopard.jpg`, `zebra.jpg`: photo backdrops
- `selfie_segmentation*`, `model-*.wasm`: Google MediaPipe, which separates you
  from your background (`model-*.wasm` are its model files, renamed). Keep them all.

Fonts load from Google Fonts, so you need an internet connection for the lettering.
