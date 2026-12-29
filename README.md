# Tarun Ghuge | Cloud & DevOps Portfolio

Personal portfolio of Tarun Ghuge, DevOps Engineer based in Indore, India. It covers multi-cloud infrastructure, Kubernetes, infrastructure as code, CI/CD and observability.

Built with plain HTML, CSS and JavaScript. No framework and no build step.

## Features

- Responsive layout for desktop, tablet and mobile
- Dark and light themes
- Animated delivery pipeline: Commit → Build & test → Containerise → Deploy → Observe
- Project filters with detail pop-ups
- Experience timeline
- Scroll reveal animations
- Resume download
- Respects the reduced-motion setting for pipeline animation

## Sections

About · Tech stack · Projects · Experience · Contact

## Project structure

```text
.
├── index.html                # Content and structure
├── style.css                 # Layout, themes and animations
├── script.js                 # Menu, theme, filters, pop-ups, reveal
├── Tarun-Ghuge-Resume.pdf    # Resume used by the download buttons
└── README.md
```

## Run locally

```bash
git clone https://github.com/<username>/<username>.github.io.git
cd <username>.github.io
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Deploy with GitHub Pages

1. Push the files to the root of a public repository named `<username>.github.io`.
2. Go to **Settings → Pages**.
3. Under **Source**, select **Deploy from a branch**, then `main` and `/ (root)`.
4. Save, wait a few minutes, then visit `https://<username>.github.io`.

## Customise

| To change | Edit |
| --- | --- |
| Text, projects, experience | `index.html` |
| Colours and layout | `style.css` (theme variables in `:root` and `[data-theme="light"]`) |
| Interactions | `script.js` |
| Resume | Replace `Tarun-Ghuge-Resume.pdf`, keeping the same name |

## Contact

- Email: `your-email@example.com`
- LinkedIn: `https://www.linkedin.com/in/your-profile/`
- GitHub: `https://github.com/<username>`

---

© 2026 Tarun Ghuge. All rights reserved.
