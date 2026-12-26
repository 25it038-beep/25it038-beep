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
2. Verify that all relative `./assets/...` paths referenced in `README.md` exist on disk and that all internal `#...` section anchors resolve to matching headings.
3. Confirm that all `<picture>`, `<table>`, and `<div>` tags remain balanced and render cleanly in both light and dark modes.
4. Open a Pull Request against `main` describing the changes and validation performed (see the **Open Source &amp; Collaboration** section in `README.md`).

## SVG Accessibility &amp; Alt-Text Guidance

- **Content Images:** Always provide concise, descriptive `alt` text on hero banners, section headers, project previews, and analytics cards.
- **Decorative Dividers:** Keep `alt=""` on purely decorative assets such as `assets/animated-divider.svg` so screen readers skip them cleanly.
- **Inline SVG Metadata:** Custom SVGs in `assets/` should include `role="img"`, `<title>`, and `<desc>` elements with `aria-labelledby` so they remain accessible when opened directly.
- **Responsive Sizing:** Prefer percentage widths (`width="100%"`) or bounded pixel widths without rigid fixed heights so cards scale cleanly on mobile viewports.

## Troubleshooting the Contribution Snake Workflow

If the animated contribution snake in `README.md` fails to render:

1. **Ensure the `output` branch exists:** The workflow in `.github/workflows/snake.yml` publishes SVGs to the `output` branch (`github-contribution-grid-snake.svg` and `github-contribution-grid-snake-dark.svg`).
2. **Trigger manually once:** Go to **Actions → Generate contribution snake → Run workflow** (`workflow_dispatch`) to generate the initial SVGs.
3. **Verify workflow permissions:** In **Settings → Actions → General**, confirm **Workflow permissions** allow **Read and write permissions** (matching `permissions: contents: write` in `snake.yml`).

## Pull Request Checklist

- [ ] All relative `./assets/...` paths referenced in `README.md` exist on disk.
- [ ] Dark and light `<picture>` `<source>` variants are both present and accurate.
- [ ] HTML tags (`<table>`, `<tr>`, `<td>`, `<picture>`, `<div>`) are properly closed and balanced.
- [ ] External statistics and icon images include `loading="lazy"`.
- [ ] No unverified links, fabricated metrics, or unrelated file changes are included.
