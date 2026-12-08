# PicoArt AI Viewer

Browser-local preview for PDF-compatible Adobe Illustrator (.ai), PDF and common raster images.

## v0.1
- Drag-and-drop / file picker
- PDF-compatible AI preview using PDF.js
- PDF page navigation and zoom
- Transparency checkerboard / white background
- Export current page as PNG
- Files are processed locally in the browser; no upload endpoint or analytics

AI files must be saved from Illustrator with **Create PDF Compatible File** enabled. This viewer renders the embedded PDF representation only. It does not read Illustrator's private editing model or layers. Legacy PostScript-only AI and EPS are not supported.

## Development
`npm install`, `npm run dev`, `npm test`, `npm run build`.

## GitHub Pages
The workflow builds and deploys `dist/` on pushes to `main`. Set Pages source to **GitHub Actions** in Settings → Pages. Vite base path is `/PicoArt-AI-Viewer/`.

Files stay in the browser and are not uploaded.
