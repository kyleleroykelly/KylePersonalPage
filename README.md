# KylePersonalPage

A simple, static personal landing page with a neon cyberpunk theme. Meant as a
home base for hosting personal files and project links.

## Structure

- `index.html` — the landing page
- `assets/css/style.css` — styling (colors, layout, animations)
- `assets/js/main.js` — small bits of page behavior
- `projects/` — drop project files/pages here and link to them from the
  "Projects" section in `index.html`

## Hosting on GitHub Pages

1. Push this repo to GitHub (or merge this branch into `main`).
2. In the repo, go to **Settings &rarr; Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
4. Choose the branch (e.g. `main`) and folder `/ (root)`, then save.
5. GitHub will publish the site at `https://<username>.github.io/<repo-name>/`.

## Customizing

- Edit the name, links, and project cards directly in `index.html`.
- Tweak colors in the `:root` block at the top of `assets/css/style.css`
  (`--neon-pink`, `--neon-cyan`, `--neon-purple`).
