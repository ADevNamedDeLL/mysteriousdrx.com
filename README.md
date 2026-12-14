![Mysterious Dr. X — Website](assets/images/site.png)

# Mysterious Dr. X

A preservation-focused reconstruction of the archived **Mysterious Dr. X** website, captured on February 8, 2016.

**Click <a href="https://adevnameddell.github.io/mysteriousdrx.com" target="_blank" rel="noopener noreferrer">here</a> to see the site online**

This project preserves the original site's content, animated GIF artwork, audio recordings, and black-and-red visual identity. The page layout has been adjusted only to make the material easier to read.

## Project files

- `index.html` — Main reconstructed page.
- `style.css` — Page layout and styling.
- `assets/images/` — Recovered animated GIFs and image assets.
- `assets/audio/` — Recovered Dr. X audio segments.
- `preservation/original-extraction/` — Original extracted HTML, CSS, assets, and Wayback inventory/report files.

## Layout change

The main page now uses a two-column layout:

- Animated GIFs are grouped in the left column.
- All page text, quotations, biography, dialogue descriptions, and audio players are grouped in the right column.
- On narrow screens, the columns stack so the content remains readable.

The original black background, red text, animated artwork, wording, and audio recordings are retained. The layout adjustment is the only intended presentation change. The original extracted files remain available under `preservation/original-extraction/` for comparison.

## Or Run locally

No build tools, package manager, or external framework is required. From this directory, run:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000> in a browser.

## Preservation and ownership notice

This is an independent, unofficial preservation project created for historical, archival, and educational purposes. It is not an official *How I Met Your Mother* website and is not affiliated with, endorsed by, or sponsored by the series' creators, production companies, studios, networks, or broadcasters.

*Mysterious Dr. X*, *How I Met Your Mother*, and all associated names, characters, dialogue, logos, artwork, photographs, audio recordings, and other original material remain the property of their respective rights holders and creators. No ownership of, or claim to, those materials is made by this project. The reconstructed website documents the historical presentation of the archived site; it does not imply permission, endorsement, or transfer of rights.

The original site design and Dr. X radio bumper audio credit in the recovered source identifies Aaron Drake. All rights to the original design, recordings, and other materials remain with their respective owners.

## Preservation notes

- The reconstruction uses locally stored copies of the recovered GIFs and audio files.
- The original HTML and extracted resources are retained separately for reference.
- Wayback downloader caches and temporary state files are excluded from this package.
- The original page used legacy HTML, CSS positioning, and embedded audio elements. The reconstructed page uses a modern layout and native HTML audio controls while retaining the recovered content and media.
