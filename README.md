# JustTools

100% free, No ads, all happen on the browsers, 100% private, No uploads. No tricks. Just tools.

The home page for a growing collection of free, browser-only tools.

**Website:** https://jlavista.github.io/just-tools/

## Tools

| Tool | Description | Website | Source |
|---|---|---|---|
| PDF Manager | Merge, split, reorder, and rotate PDFs; convert images to PDF pages. | [Open tool](https://jlavista.github.io/pdf-manager/) | [Repository](https://github.com/jlavista/pdf-manager) |
| QR Code Generator | Turn links into QR codes and download PNG or SVG files. | [Open tool](https://jlavista.github.io/qr-code/) | [Repository](https://github.com/jlavista/qr-code) |
| Voice Tools | Record, split, cut, join, and export audio; transcribe speech on the device. | [Open tool](https://jlavista.github.io/voice-tools/) | [Repository](https://github.com/jlavista/voice-tools) |
| Image Utilities | Resize, compress, convert, and watermark images; control metadata, cover faces, remove backgrounds, and download ZIPs. | [Open tool](https://jlavista.github.io/image-utilities/) | [Repository](https://github.com/jlavista/image-utilities) |
| PDF Compare | Compare wording, numbers, and punctuation between two PDFs with highlighted changes and page references. | [Open tool](https://jlavista.github.io/pdf-compare/) | [Repository](https://github.com/jlavista/pdf-compare) |
| Teleprompter | Read scripts at an adjustable pace, mirror text for glass, record camera and microphone, and download video. | [Open tool](https://jlavista.github.io/teleprompter/) | [Repository](https://github.com/jlavista/teleprompter) |
| Mind Map | Connect ideas with branches and colors, keep a private local library, and export JSON, ZIP, SVG, PNG, or PDF. | [Open tool](https://jlavista.github.io/mind-map/) | [Repository](https://github.com/jlavista/mind-map) |

The directory is static HTML and CSS with no application dependencies, build step, or accounts. A Cloudflare Web Analytics script provides cookie-free traffic and performance statistics, disclosed in the footer. The directory works without JavaScript or when analytics is blocked. The linked tools process documents, links, audio, images, scripts, videos, and mind maps locally in the browser. Voice Tools downloads a speech model on first transcription use, after permission; recordings and transcripts remain on the device. Image Utilities self-hosts its image, AI, and metadata libraries and models, loads advanced features when needed, and does not include analytics. PDF Compare uses self-hosted PDF and text-comparison libraries without analytics or sign-in. Teleprompter uses native browser camera, microphone, and video-encoding APIs without runtime dependencies or analytics; scripts and recordings remain on the device. Mind Map keeps its library in browser storage, uses self-hosted ZIP and PDF libraries, and includes no analytics or accounts. Its public repository contains the application, not users' maps or backups.

Analytics sends ordinary page-traffic and performance data to Cloudflare, not document contents, filenames, form values, URLs entered into the QR generator, audio, transcripts, images, scripts, videos, or mind maps. The public beacon token is shared across `/just-tools/`, `/pdf-manager/`, `/qr-code/`, and `/voice-tools/` under `jlavista.github.io`; use the page-path breakdown in Cloudflare to compare tools. GitHub Pages also receives ordinary website and asset requests. "No uploads" refers to user files and entered links, not analytics requests or model downloads.

## Add a tool

Add a new `.tool-card` link inside `.tool-grid` in `index.html`, with a unique heading and description ID, a short description, its supported formats, and its website URL. Update the tool count in `.badge` and the table above. Follow the existing cards for consistent styling and accessibility.

## Run locally

Serve this directory with any static web server:

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://localhost:8000`. The directory also works without JavaScript.

## GitHub Pages

In **Settings > Pages**, deploy from the `main` branch and **/ (root)**. Keep `index.html`, `styles.css`, `icon.svg`, and `.nojekyll` in the repository root. Asset paths are relative, so the site works under `/just-tools/`.
