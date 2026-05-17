<div align="center">

# Idriz Zuncheski — Portfolio

### A portfolio website built by Haris

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0969da?style=for-the-badge&logo=github)](https://x-haris.github.io/idriz-zuncheski-portfolio/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![React](https://img.shields.io/badge/React%2018-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Babel](https://img.shields.io/badge/Babel-F9DC3E?style=for-the-badge&logo=babel&logoColor=black)](https://babeljs.io/)

</div>

---

A portfolio website for **Idriz Zuncheski**, Mechanical Engineer specializing in Robotics & Automation.
The site features a signature scroll-driven reveal mechanic — a robotic hand grips and lifts a
hood panel to uncover the portfolio content underneath.

## Live Demo

**[https://x-haris.github.io/idriz-zuncheski-portfolio/](https://x-haris.github.io/idriz-zuncheski-portfolio/)**

## Features

- **Scroll-driven reveal** — a robotic hand physically opens a hood to expose portfolio content
- **Three reveal mechanics** — Hood (default), Iris, and Unfold — switchable at runtime
- **Tweaks panel** — live customization: accent color, background theme, reveal speed, grip variant, and density
- **Three background themes** — Charcoal, Navy, and Black
- **Six navigation sections** — Home, Projects, About, Skills, Experience, Contact
- **In-page sub-views** — project case studies, full resume, skill stack, and bio open within the panel
- **Featured projects:**
  - 6-DOF robot arm with harmonic-drive joints (±0.15 mm repeatability, 38% cycle time improvement)
  - Tabletop automation cell (22 s takt, 99.4% yield, 71% warranty reduction)
  - Autonomous mobile warehouse platform (97% mission completion across hostile aisles)
- **Keyboard support** — ESC to dismiss sub-views; tab-accessible navigation
- **Responsive** — scales from mobile to widescreen
- **Zero build step** — React 18 and Babel via CDN; no npm, no bundler

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styles | Pure CSS3 (custom properties, grid, flexbox, 3D transforms) |
| UI Framework | React 18 (via unpkg CDN) |
| JSX Transform | Babel Standalone (via unpkg CDN) |
| Fonts | Space Grotesk, Inter, JetBrains Mono (Google Fonts) |
| Hosting | GitHub Pages |

## Run Locally

No installation required. Just open the file:

```bash
# Option 1 — double-click
# Open index.html in your browser.

# Option 2 — VS Code Live Server
# Install "Live Server" extension → right-click index.html → "Open with Live Server"

# Option 3 — Python one-liner (from the project folder)
python -m http.server 8080
# Then visit http://localhost:8080
```

> **Note:** Opening `index.html` directly as a `file://` URL works in most browsers.
> If JSX fails to load, use Live Server or the Python server instead.

## Clone

```bash
git clone https://github.com/x-haris/idriz-zuncheski-portfolio.git
cd idriz-zuncheski-portfolio
# Open index.html
```

## File Structure

```
idriz-zuncheski-portfolio/
├── index.html          # Entry point — loads React, Babel, and all JSX modules
├── styles.css          # All styling (3D transforms, themes, animations)
├── app.jsx             # Root App component, scroll-driven animation engine
├── parts.jsx           # Hero, nav, section layouts, revealed content
├── pages.jsx           # In-paper sub-views (projects, resume, about, skills)
├── hand.jsx            # Robotic arm component (frame-based PNG animation)
├── tweaks-panel.jsx    # Tweaks panel shell and reusable form controls
├── tweaks-mount.jsx    # Connects tweaks controls to the app state
└── assets/
    ├── robot-arm.png
    ├── arm-frame-0.png
    ├── arm-frame-1.png
    ├── arm-frame-2.png
    └── arm-frame-3.png
```

## Customization

The Tweaks panel (bottom-right corner) exposes:

| Control | Options |
|---|---|
| Reveal mechanic | Hood / Iris / Unfold |
| Reveal speed | 0.5× — 2.0× |
| Background tone | Charcoal / Navy / Black |
| Accent color | Any hex color |
| Density | Cozy / Default / Spacious |
| Grip variant | Default / Claw / Pinch / Relaxed |

## Credits

- Built by **Haris**
- Built with [React](https://react.dev/) + [Babel Standalone](https://babeljs.io/docs/babel-standalone)
- Fonts by [Google Fonts](https://fonts.google.com/)
- Hosted on [GitHub Pages](https://pages.github.com/)

---

<div align="center">
<sub>© 2025 Haris</sub>
</div>
