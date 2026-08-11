# Aming Tu Prize Website

This project is now maintained as a static website. The active site is served
directly from the project root and does not require Node.js, Vinext, npm, or a
build step.

## Files

- `index.html`: main page
- `styles.css`: site styles
- `images/`: local image assets

## Open Locally

Open `index.html` directly in a browser.

For a local preview server, run:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Then open:

```text
http://localhost:8080/
```

## Deploy

Upload the project root files needed by the static site to any static web
hosting location:

- `index.html`
- `styles.css`
- `images/`

No Node.js framework, build step, package install, or server-side runtime is
required.
