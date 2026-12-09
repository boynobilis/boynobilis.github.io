# Bismark Obeng Yeboah — Personal Portfolio

A responsive, single-page personal portfolio built from scratch with **semantic HTML5, modern CSS and vanilla JavaScript** — no frameworks, no build step. Created for the Hack The Boyz Web Development Lab 01 (Create & Deploy a Personal Portfolio Website).

**Live site:** https://boynobilis.github.io/
**Repository:** https://github.com/boynobilis/boynobilis.github.io

---

## Features

- **Responsive by design** — fluid layouts tested at mobile (≤ 420px), tablet (≤ 768px) and desktop (≥ 1024px) widths.
- **Single-page sections** — Home, About, Skills, Projects and Contact with smooth anchor scrolling.
- **Sticky glass navigation** — highlights the current section as you scroll; collapses into an accessible mobile menu.
- **Dark theme with indigo neon accents** — custom properties for easy re-theming.
- **Scroll-reveal animations** — powered by `IntersectionObserver`, and automatically disabled for users who prefer reduced motion.
- **Working contact form** — builds a pre-filled `mailto:` link, so it works on static hosting with no backend.
- **Accessible** — skip link, semantic landmarks, visible focus states, ARIA labels and keyboard support.
- **Fast and dependency-free** — only external request is Google Fonts; everything else is local.

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML5 (semantic, ARIA) |
| Styling | CSS3 — custom properties, Grid, Flexbox, `clamp()`, media queries |
| Behaviour | Vanilla JavaScript (ES5-safe, IIFE-scoped) |
| Hosting | GitHub Pages |

## Project structure

```
.
├── index.html          # Single-page markup (all five sections)
├── styles.css          # Theme, layout and responsive rules
├── script.js           # Nav, scroll spy, reveal animations, contact form
├── assets/
│   └── favicon.svg     # "B" monogram favicon
└── README.md
```

## Run locally

No installation needed — just open the site:

1. Double-click `index.html`, **or**
2. Serve it locally (recommended):

```powershell
python -m http.server 8000
# then visit http://127.0.0.1:8000
```

## Deploy on GitHub Pages

This repository is named **`boynobilis.github.io`**, which is a GitHub *user site* — Pages publishes it automatically from the default branch.

If you rename or move the project:

1. Push the files to a repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`.
4. Save and wait for the build to finish.

The site will be available at `https://<username>.github.io/<repository>/`.

## Customise

- **Photo:** add a square headshot at `assets/profile.jpg` — it replaces the `BOY` monogram automatically. Until then, the monogram is shown.
- **Content:** edit the text directly in `index.html` (bio, skills, projects, contact details).
- **Colours:** change the CSS custom properties at the top of `styles.css` (`--accent`, `--accent-2`, `--bg`, …).
- **Projects:** replace the sample projects in the Projects section with your own work.
- **Socials:** add more links to the `.socials` block and Contact section (LinkedIn, X, WhatsApp, etc.).

## Author

**Bismark Obeng Yeboah**
Cybersecurity Student & Web Developer — Ghana

- Email: [bismarkobengyeboah111@gmail.com](mailto:bismarkobengyeboah111@gmail.com)
- GitHub: [@boynobilis](https://github.com/boynobilis)

---

Built for **Hack The Boyz — Web Development, Class 1 (Practical Lab 01)**.
