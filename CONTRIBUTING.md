# Contributing to `25it038-beep`

Thank you for collaborating on this GitHub profile repository! This guide documents the repository structure, custom SVG asset conventions, and automation workflows.

## Repository Structure

```text
.
├── .github/workflows/
│   └── snake.yml              # Generates light/dark contribution snake SVGs to the `output` branch
├── assets/
│   ├── backgrounds/           # Spotlight background SVGs (dark & light)
│   ├── project-previews/      # Project cover artwork SVGs
│   ├── sections/              # Section header banners (dark & light)
│   ├── animated-divider.svg   # Decorative section divider
│   ├── hero-dark.svg          # Hero banner (dark theme)
│   ├── hero-light.svg         # Hero banner (light theme)
│   ├── lanyard.svg            # Animated identity card
│   ├── orbital-identity.svg   # Animated skills orbital map
│   └── signature.svg          # Animated signature
└── README.md                  # Main GitHub profile README
```

## Theme & Asset Conventions

- **Dark / Light Theme Support:** Banners and section headers use HTML `<picture>` elements with `prefers-color-scheme: dark` and `prefers-color-scheme: light` `<source>` tags so the profile adapts automatically to GitHub's theme settings.
- **Project Cover Artwork:** Files in `assets/project-previews/` are custom SVG cover artwork. To replace a cover with a real screenshot, add `assets/project-previews/<name>.png` and update the corresponding `<img>` path in `README.md`.
- **Contribution Snake Workflow:** `.github/workflows/snake.yml` runs every 12 hours (and on `workflow_dispatch`) to generate `github-contribution-grid-snake.svg` and `github-contribution-grid-snake-dark.svg` onto the `output` branch.

## Setup & Testing Changes

1. Clone the repository and create a feature branch:
   ```bash
   git clone https://github.com/25it038-beep/25it038-beep.git
   cd 25it038-beep
   git checkout -b <your-branch-name>
   ```
2. Verify that all relative `./assets/...` paths referenced in `README.md` exist on disk.
3. Confirm that all `<picture>`, `<table>`, and `<div>` tags remain balanced and render cleanly in both light and dark modes.
4. Open a Pull Request against `main` describing the changes and validation performed.
