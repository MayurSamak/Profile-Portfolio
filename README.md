# Mayur Samak — Profile Portfolio

### Developer. Cyber security explorer. Creator.

A production-grade personal portfolio for **Mayur Samak**, CSE (Cyber Security) student, full-stack developer, AI & automation builder, and Hindi content creator — built to show real shipped work, not placeholders.

**Live site:** https://mayursamak.github.io/Profile-Portfolio/  
**Repository:** https://github.com/MayurSamak/Profile-Portfolio  
**GitHub profile:** https://github.com/MayurSamak

---

## Why this portfolio exists

Most student portfolios list skills. This one shows products:

- A Wi-Fi diagnostic platform with its own local auto-fix agent
- AI assistants and platforms — Jarvis, NexaMind, LARA
- A weekly Hindi horror / history / movie YouTube series
- A Hinglish group-roast podcast with 3D animated hosts
- Cinematic lyric videos with real character motion
- A TV launcher, car showcase websites, clipping tools, and a guest-house booking site

Twelve builds, one standard: **make it real, make it work, ship it.**

---

## Features

### Design
- **Production editorial theme** — clean typography, generous whitespace, hairline rules, one restrained accent colour. No AI-looking rainbow gradients, glow blobs, or glassmorphism.
- **4 switchable themes** from the nav picker:
  - Editorial Light
  - Charcoal Dark
  - Warm Sand
  - Deep Teal
- **Two-section theme alternation** — two light sections, two dark sections, repeating down the page with smooth fades between blocks, so the page never feels all-white or all-dark.
- **Neat SVG icons everywhere** — nav, disciplines, every project card, skills, filters, GitHub, contact, and footer. No emoji icons.

### Showreel
- **Big, wide 16:9 reel panel**, full frame visible, subject never cropped.
- Muted looping background video with poster fallback and play/pause control.
- Pauses off-screen and respects reduced-motion settings.

### Motion
- Subtle fade/slide reveal on scroll — tasteful, never gimmicky.
- Smooth scrolling, scroll-progress indicator, active-section nav highlighting.
- Fully responsive: desktop, tablet, and phone portrait with no overflow.

### Content
- Hero with real GitHub avatar, verified bio, and live links.
- Filterable project grid — filter by lane (AI, web, video & creator, tools).
- Skills grouped by discipline, no fake percentage bars.
- GitHub section with profile and repository links.
- "Right now" section: what is currently in production.
- Contact call-to-action via GitHub.

---

## Projects shown

| # | Project | What it is |
|---|---|---|
| 1 | **Wi-Fi Check & Fix + Auto-Fix Agent** | Web dashboard + local PC agent: speed/DNS/stability diagnostics, fix plan, DNS repair, router restart, security checks. Live app + [WIFI-Fix repo](https://github.com/MayurSamak/WIFI-Fix) |
| 2 | **J.A.R.V.I.S. by MS** | Voice AI assistant PWA — wake word, generators (image/video/slides/app/website), browser, translator, Python companion daemon |
| 3 | **NexaMind** | Free AI platform — chat, code, image, video, and slides in one place |
| 4 | **LARA AI Platform** | Voice-first creator AI prototype |
| 5 | **Hindi Horror / History / Movie Series** | Weekly Hindi narrated YouTube episodes with Shorts teasers |
| 6 | **Weekly Hinglish Group Podcast** | Group-roast podcast, fresh guest trio every episode |
| 7 | **3D Animated Podcasters** | 3D hosts with lip-sync, emotion, and viral highlight cuts in 16:9 + 9:16 |
| 8 | **MS-TV-Launcher** | Android TV launcher with cinematic 4K wallpapers |
| 9 | **Classic × Latest Car Website** | Lamborghini Miura × Huracán showcase site |
| 10 | **GTA Clipping Pipeline** | Own-footage clipping automation with captions |
| 11 | **Lyric Videos** | Cinematic split-screen lyric videos, real character motion, weather scene by scene |
| 12 | **OM Guest House, Sirsi** | Rooms, amenities, gallery, and booking website |

---

## Tech stack

- **HTML5 · CSS3 · JavaScript** — single-file static site, no build step
- **SVG icons** — inline, crisp at every size
- **CSS custom properties** — 4 themes + section alternation from one variable system
- **GitHub Pages** — free hosting, deploys on every commit to `main`
- Responsive layout, reduced-motion support, semantic sections

No frameworks, no trackers, no invented stats. Fast to load, easy to maintain.

---

## Run locally

```bash
git clone https://github.com/MayurSamak/Profile-Portfolio.git
cd Profile-Portfolio
```

Then either:

- Double-click `index.html`, or
- Serve it properly:

```bash
python -m http.server 8080
# open http://localhost:8080
```

---

## Deploy on GitHub Pages

1. Push `index.html` to the `main` branch of this repository.
2. Repository → **Settings → Pages**.
3. Source: **Deploy from a branch** → Branch: **`main`** / **`/ (root)`** → **Save**.
4. Wait 1–2 minutes.
5. Live at: **https://mayursamak.github.io/Profile-Portfolio/**

Every future commit to `main` redeploys automatically.

> Tip: add the live URL under the repo's **About → Website** so visitors see a clickable link on the repo page.

---

## Customize

- **Projects:** edit the project cards in `index.html` — title, description, lane filter, live/repo links, icon.
- **Themes:** change the CSS variables for Editorial Light, Charcoal Dark, Warm Sand, and Deep Teal in one place; section alternation follows automatically.
- **Reel:** replace the hero video file/poster; keep it muted, looping, `playsinline`, and wide 16:9 for the neat fit.
- **Bio/links:** update the hero, GitHub section, and contact CTA with your latest profile details.
- **Accent colour:** one variable controls the burnt-orange accent across themes.

---

## Author

**Mayur Samak** — [@MayurSamak](https://github.com/MayurSamak)

> CSE Cyber Security Student | Full-Stack Developer | Cybersecurity Explorer | AI & Automation Builder | Creator of Smart Tools & Modern Web Apps

- GitHub: https://github.com/MayurSamak
- Portfolio: https://mayursamak.github.io/Profile-Portfolio/
- Wi-Fi Fix repo: https://github.com/MayurSamak/WIFI-Fix
- Wi-Fi Fix live app: https://wifi-fix-dns.netlify.app
- Jarvis live: https://jarvisbyms.netlify.app

---

## License

Personal portfolio — code structure may be referenced for learning; content, branding, and media belong to Mayur Samak.

---

*Built in public. Shipped, not promised.*
