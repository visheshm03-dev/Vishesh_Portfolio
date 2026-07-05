# Vishesh Mahadik — Portfolio

Personal portfolio site for Vishesh Mahadik, Project Manager · Digital Transformation (Dubai, UAE).

**Live:** deployed on Vercel

## Stack

Plain HTML / CSS / JavaScript — no build step, no dependencies. Deploys as a static site.

## Structure

```
index.html    — single-page site (hero, metrics, capabilities, projects, about, experience, insights, contact)
styles.css    — all styling (dark theme, responsive)
script.js     — nav, scroll reveal, metric count-up, project filters
assets/       — profile photo
```

## Local development

Open `index.html` directly in a browser, or serve the folder:

```bash
npx serve .
```

## Deployment

Connected to Vercel — every push to `main` deploys automatically. No build configuration needed (static site, output directory = root).
