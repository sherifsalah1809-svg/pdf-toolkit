# PDF Toolkit

A browser-based PDF toolkit — merge, split, organize, compress, convert, protect, watermark and run OCR on PDFs, entirely client-side. Nothing is uploaded to any server.

**Live app:** hosted via GitHub Pages at this repo's Pages URL (see the repo's "About" section / Settings → Pages once enabled).

## Features
- Merge & split PDFs
- Organize pages (reorder, rotate, delete) with a thumbnail grid
- Compress (rasterize or optimize embedded images while keeping text selectable)
- Convert images ⇄ PDF
- Extract text from scans via OCR (optional searchable-PDF output)
- Add/remove a password
- Add a text watermark and page numbers

## Running locally
Just open `index.html` in a browser — no build step, no server. All processing happens in your browser using pdf-lib, pdf.js, Tesseract.js, JSZip and CryptoJS (all loaded from public CDNs).
