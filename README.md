# Vishesh Mahadik — Portfolio

Personal portfolio site for Vishesh Mahadik, Program &amp; Project Manager (Dubai, UAE).

**Live:** deployed on Vercel

## Stack

Plain HTML / CSS / JavaScript — no build step, no dependencies. Deploys as a static site.

## Structure

```
index.html    — single-page site (hero + intro video, metrics, capabilities,
                projects, about, experience, insights, contact)
styles.css    — all styling (dark theme, responsive)
script.js     — nav, scroll reveal, metric count-up, project filters
assets/       — profile photo, intro video + poster, downloadable résumé
```

## Notes

- **Intro video** (`assets/intro.mp4`) is H.264/AAC 1080p, web-optimized with
  `+faststart`. The source footage was HEVC/H.265, which does not play in
  Chrome or Firefox — re-encode any replacement to H.264 before committing.
- **Scroll reveal** is scoped to a `.js` class set on `<html>`, so the page
  stays fully readable if JavaScript is blocked or fails. Metric numbers
  likewise ship with their final values in the HTML and animate only as an
  enhancement.

## Local development

Open `index.html` directly in a browser, or serve the folder:

```bash
npx serve .
```

## Deployment

Connected to Vercel — every push to `main` deploys automatically. No build configuration needed (static site, output directory = root).
