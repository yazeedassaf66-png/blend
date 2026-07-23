# AGENTS.md

## Project

Static one-page marketing site for Blend Coffee House. No frameworks, no bundler, no package.json — `index.html` is the entire deployable site (inline `<style>` and `<script>`).

## Conventions

- Keep everything in `index.html` unless the site grows enough to justify splitting into separate CSS/JS files.
- Color palette and typography are defined as CSS custom properties at the top of the `<style>` block (`--ink`, `--espresso`, `--cream`, `--gold`, `--ember`, etc.) — reuse these tokens rather than hardcoding new colors.
- Sections are built dynamically where content is list-like (gallery grid, review carousel) via small JS snippets near the bottom of the file that populate a container by id (`galleryGrid`, `reviewTrack`).
- The gallery section (`#gallery`) renders from the `galleryItems` array (tag + image URL). Photos currently point to Unsplash placeholder URLs — swap in real branded photography when available by replacing the `img` values.
- Social links live in the footer `.social-row`; the Instagram link points to `https://www.instagram.com/blend_coffeehouse`.

## Non-obvious decisions

- No build tooling was introduced because the source template was a fully self-contained static HTML file — adding a framework would be unnecessary overhead for a single page.
