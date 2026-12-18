# 👨‍💻 Mayur Samak — Profile Portfolio

### Developer. Cyber security explorer. Creator.

[![Live Site](https://img.shields.io/badge/Live%20Site-mayursamak.github.io-2ea44f?style=flat-square)](https://mayursamak.github.io/Profile-Portfolio/)
[![GitHub Pages](https://img.shields.io/badge/Hosting-GitHub%20Pages-222222?style=flat-square&logo=github)](https://github.com/MayurSamak/Profile-Portfolio)
[![HTML5](https://img.shields.io/badge/HTML5-Single%20File-E34F26?style=flat-square&logo=html5&logoColor=white)](#-tech-stack)
[![CSS3](https://img.shields.io/badge/CSS3-4%20Themes-1572B6?style=flat-square&logo=css3&logoColor=white)](#-tech-stack)
[![JavaScript](https://img.shields.io/badge/JavaScript-No%20Framework-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](#-tech-stack)

**Profile Portfolio** is the production personal website of **Mayur Samak** — CSE (Cyber Security) student, full-stack developer, AI & automation builder, and Hindi content creator. It presents shipped products, live applications, and creator series in one fast, accessible, single-file website. No placeholders. No invented statistics. Every project shown is real work, in production or in active development.

This guide covers the **two sides of the portfolio** — the live website visitors use, and the repository that powers it — explained one after another:

| Part | What it is | Who it's for |
|---|---|---|
| 🌐 **Live website** | The public portfolio at [mayursamak.github.io/Profile-Portfolio](https://mayursamak.github.io/Profile-Portfolio/), hosted free on GitHub Pages. Nothing to install. | Recruiters, collaborators, clients, and anyone evaluating Mayur's work. |
| 🛠️ **This repository** | A single self-contained `index.html` — markup, styles, themes, icons, and scripts in one file — plus this README. | Developers who want to inspect, run, customize, or learn from the implementation. |

> **The one-line rule:** the website *proves the work*. The repository *proves the engineering*. One link shows twelve real builds; one file shows how cleanly they are presented — four themes, neat icons, a wide cinematic reel, and zero framework overhead.

---

## 🗺️ How it works — the architecture in 30 seconds

```
┌──────────────────────────────┐        ┌──────────────────────────────┐        ┌──────────────────────┐
│  👨‍💻 MAYUR (author)           │        │  🛠️ GITHUB REPOSITORY        │        │  🌐 VISITOR          │
│                              │  push  │                              │  HTTPS │                      │
│  Edits index.html            │ ─────► │  MayurSamak/Profile-Portfolio│ ─────► │  Any browser,        │
│  Commits to main             │        │  GitHub Pages builds & hosts │        │  phone or desktop    │
│  Updates projects & themes   │        │  Static files, global CDN    │        │  No install, no login│
└──────────────────────────────┘        └──────────────────────────────┘        └──────────────────────┘
```

Three parts, three responsibilities:

1. **The author** maintains one file. Adding a project, changing a theme, or updating the reel is a single edit and a single commit — there is no build pipeline to break.
2. **GitHub Pages** hosts the static site directly from the `main` branch. Every commit redeploys automatically, typically within one to two minutes.
3. **The visitor** receives a fast, responsive page: hero, wide showreel, featured build, filterable project grid, skills, GitHub section, current production, and contact — readable on a phone portrait or a desktop monitor with no horizontal overflow.

**Single-file by design.** Markup, CSS custom properties, inline SVG icons, and vanilla JavaScript live together in `index.html`. The result loads quickly, deploys anywhere static files are accepted, and remains easy to audit end to end.

---

## 🌐 SECTION 1 — The Live Website

### What you get

A complete production portfolio at **https://mayursamak.github.io/Profile-Portfolio/** — editorial typography, generous whitespace, hairline rules, one restrained burnt-orange accent, and motion kept subtle and purposeful. The design standard is deliberate: premium and human-made, with no rainbow gradients, glow effects, glassmorphism, or emoji iconography.

### Visit it (10 seconds, no install)

1. Open [mayursamak.github.io/Profile-Portfolio](https://mayursamak.github.io/Profile-Portfolio/).
2. Switch themes from the picker in the navigation — **Editorial Light**, **Charcoal Dark**, **Warm Sand**, or **Deep Teal**.
3. Filter the project grid by lane, open live builds, or follow the GitHub links.
4. Share the link anywhere — it works for every visitor, on phone or desktop.

### What every visitor can do

| Feature | What it does | Why it matters |
|---|---|---|
| 🎬 **Wide showreel** | A big, wide 16:9 reel panel with the full frame visible — muted, looping, with poster fallback and play/pause control | Real character motion is shown, not described. The subject is never cropped |
| 🎨 **4 production themes** | Editorial Light, Charcoal Dark, Warm Sand, and Deep Teal from one CSS variable system | One portfolio, four professional moods — contrast stays correct in every theme |
| 🔁 **Two-section alternation** | Two light sections, two dark sections, repeating down the page with smooth fades between blocks | The page never feels all-white or all-dark; rhythm guides the scroll |
| 🧭 **Neat SVG icons** | Inline vector icons across navigation, disciplines, every project card, skills, filters, GitHub, contact, and footer | Crisp at every size, consistent in style, no emoji substitutes |
| ⭐ **Featured build** | Wi-Fi Check & Fix with its Auto-Fix Agent, presented with live and repository links | The strongest product leads; evidence before claims |
| 🗂️ **Filterable project grid** | Twelve builds filterable by lane — AI, web, video & creator, tools | A recruiter and a creator client each find their lane in seconds |
| 🧰 **Skills, honestly grouped** | Development, cyber security, AI & automation, and creator production — no percentage bars | Skills are tied to shipped projects, not self-scored numbers |
| 🐙 **GitHub section** | Real avatar, verified bio, profile and repository links | Identity is verifiable in one click |
| 🔴 **Right now** | What is currently in production this week | The portfolio is a living record, not a static snapshot |
| 📱 **Fully responsive** | Desktop, tablet, and phone portrait layouts with no overflow | Most first visits happen on a phone; the layout respects that |

### What Section 1 honestly does not do

- ❌ **No contact form or backend.** Contact runs through GitHub, where identity is already verified — no form spam, no server to maintain.
- ❌ **No tracking or analytics scripts.** The page does not profile its visitors.
- ❌ **Theme choice is session-only.** The static page applies your theme immediately and defaults from your system light/dark preference on the next visit; it stores nothing in your browser.
- ✅ Instead, everything a visitor needs is one tap away: live builds, repositories, and the GitHub profile.

Want to run or modify the site yourself? That's Section 2.

---

## 🛠️ SECTION 2 — This Repository

### What you get

```
Profile-Portfolio/
├── index.html    ← the entire website: markup, themes, icons, reel, scripts
└── README.md     ← this guide
```

### Run it locally (1 minute)

```bash
git clone https://github.com/MayurSamak/Profile-Portfolio.git
cd Profile-Portfolio
```

Then either double-click `index.html`, or serve it properly:

```bash
python -m http.server 8080
# open http://localhost:8080
```

No dependencies. No build step. No environment variables.

### Deploy it (GitHub Pages, 2 minutes)

1. Push `index.html` to the `main` branch.
2. Repository → **Settings → Pages**.
3. Source: **Deploy from a branch** → Branch: **`main`** / **`/ (root)`** → **Save**.
4. Wait one to two minutes.
5. Live at **https://mayursamak.github.io/Profile-Portfolio/**.

Every future commit to `main` redeploys automatically. Add the live URL under the repository's **About → Website** so visitors see a clickable link on the repo page.

### 🎛️ Every section, explained

| Section | Purpose — what it actually shows |
|---|---|
| **Hero** | Name, role line, verified bio, and primary links — identity and positioning in the first screen |
| **Showreel** | Wide 16:9 cinematic reel with caption and play/pause; pauses off-screen and respects reduced-motion settings |
| **01 — What I build** | Three disciplines — smart tools & web apps, cyber security hands-on, creator & storyteller |
| **02 — Featured build** | Wi-Fi Check & Fix + Auto-Fix Agent with live app and [WIFI-Fix repository](https://github.com/MayurSamak/WIFI-Fix) links |
| **03 — Projects & series** | Twelve numbered project cards with icons, lane filters, and live/repository links where available |
| **04 — Skills** | The toolkit grouped by discipline, drawn from what the projects are actually built with |
| **05 — GitHub** | Profile card and repository links; snapshot verified from GitHub |
| **06 — Right now** | Current production: weekly Hindi series, group podcast, Wi-Fi Fix hardening, next repositories |
| **Contact / footer** | GitHub call-to-action and closing links |

### 🗂️ Projects shown

| # | Project | What it is |
|---|---|---|
| 1 | **Wi-Fi Check & Fix + Auto-Fix Agent** | Web dashboard + local PC agent: speed/DNS/stability diagnostics, fix plan, DNS repair, router restart, security checks. [Live app](https://wifi-fix-dns.netlify.app) · [Repository](https://github.com/MayurSamak/WIFI-Fix) |
| 2 | **J.A.R.V.I.S. by MS** | Voice AI assistant PWA — wake word, image/video/slides/app/website generators, browser, translator, Python companion daemon. [Live](https://jarvisbyms.netlify.app) |
| 3 | **NexaMind** | Free AI platform — chat, code, image, video, and slides in one place |
| 4 | **LARA AI Platform** | Voice-first creator AI prototype |
| 5 | **Hindi Horror / History / Movie Series** | Weekly Hindi narrated YouTube episodes with Shorts teasers |
| 6 | **Weekly Hinglish Group Podcast** | Group-roast podcast with a fresh guest trio every episode |
| 7 | **3D Animated Podcasters** | 3D hosts with lip-sync, emotion, and viral highlight cuts in 16:9 + 9:16 |
| 8 | **MS-TV-Launcher** | Android TV launcher with cinematic 4K wallpapers |
| 9 | **Classic × Latest Car Website** | Lamborghini Miura × Huracán showcase website |
| 10 | **GTA Clipping Pipeline** | Own-footage clipping automation with captions |
| 11 | **Lyric Videos** | Cinematic split-screen lyric videos — real character motion, weather scene by scene |
| 12 | **OM Guest House, Sirsi** | Rooms, amenities, gallery, and booking website |

### 🧰 Tech stack

| Layer | Technology | Notes |
|---|---|---|
| Structure | **HTML5** | Semantic sections, numbered editorial layout |
| Styling | **CSS3 custom properties** | Four themes + two-section alternation from one variable system |
| Behaviour | **Vanilla JavaScript** | Theme picker, project filters, reel control, scroll reveal, active-section highlighting |
| Icons | **Inline SVG** | One consistent icon set, crisp at every size |
| Media | **Muted looping video** | Poster fallback, `playsinline`, reduced-motion support |
| Hosting | **GitHub Pages** | Free static hosting, automatic deploy on commit |

No frameworks. No trackers. No invented statistics. Fast to load, straightforward to maintain, and portable to any static host.

### 🔄 Updating the portfolio

1. Edit `index.html` — project cards, themes, reel, or bio.
2. Commit and push to `main`.
3. GitHub Pages redeploys automatically within one to two minutes.
4. Hard-refresh the live site to confirm the change; check phone portrait as well as desktop.

**Customize in one place each:** project cards carry their own title, description, lane, icon, and links; theme colours live in the CSS variables; the accent colour is a single variable; the reel is one video element with its poster.

---

## 🛡️ Security & privacy — the full promise

- **Static by architecture.** There is no server, database, login, or form — therefore no credential store and no visitor data to leak.
- **No tracking.** No analytics, advertising, or fingerprinting scripts are loaded.
- **No stored preferences.** Theme selection applies for the session only; nothing is written to browser storage.
- **Verified identity links.** GitHub profile and repository links point to the author's real accounts; live-build links point to the author's own deployments.
- **Honest content standard.** Project descriptions state what each build does; skills are grouped without fabricated percentages; the GitHub snapshot is dated where shown.
- **Safe to share.** The live link exposes only what the page displays. Sharing it cannot expose the author's PC, network, or accounts.

## 🧯 Troubleshooting — when something doesn't work

| Symptom | Likely cause | Fix |
|---|---|---|
| Live site shows 404 | GitHub Pages not enabled, or first build still running | Settings → Pages → branch `main` / root → Save; wait one to two minutes and refresh |
| Old version still showing | Browser cache after a new commit | Hard-refresh (Ctrl+Shift+R); confirm the commit is on `main` |
| Reel does not autoplay | Browser autoplay policy or reduced-motion setting | Tap the play control; the poster frame is shown until playback starts |
| Theme reset after reload | By design — static page stores no preference | Re-select the theme from the nav picker; default follows your system light/dark setting |
| Layout broken on phone | Very old cached stylesheet inside the single file | Hard-refresh; the current build is verified with zero mobile overflow |
| Project filter shows nothing | Lane with no matching cards selected after an edit | Choose **All**, or check the card's lane value in `index.html` |
| GitHub Pages deploy delayed | Pages build queue | Check the repository **Actions** / Pages status; typical deploy is one to two minutes |

## ❓ FAQ

**Is this a repository or a project?**
Both, in the standard GitHub sense: the **repository** is `MayurSamak/Profile-Portfolio`, the **project** is the portfolio website inside it, and **GitHub Pages** is the free hosting that makes it live.

**Why a single HTML file instead of a framework?**
The portfolio's job is presentation, not application state. One file loads fast, deploys anywhere, has no dependency surface, and can be audited completely. Frameworks earn their place in the products this page showcases.

**Can I use this structure for my own portfolio?**
The code structure may be referenced for learning. Content, branding, project descriptions, and media belong to Mayur Samak — replace all of them with your own work.

**How are the four themes implemented?**
CSS custom properties. Each theme redefines the same variables — background, surface, text, accent, borders — and the two-section light/dark alternation derives from those variables, so contrast stays correct in every theme.

**Does the site collect visitor data?**
No. It is static files with no analytics, no forms, and no browser storage.

**How often is it updated?**
As work ships. The **Right now** section reflects current production, and new repositories are added to the grid as they land on GitHub.

## 🚀 Roadmap

- **More repositories in public** — Jarvis, MS-TV-Launcher, and the clipping tools are headed to GitHub next, each joining the project grid with live and repository links.
- **Wi-Fi Fix, production level** — continued hardening of the dashboard and agent pair, reflected in the featured-build section.
- **Creator series cadence** — weekly Hindi horror/history/movie episodes and the Hinglish group podcast, with highlight cuts in 16:9 and 9:16.
- **Portfolio refinements** — additional case-study detail per project as builds mature, keeping the single-file architecture.

## ✅ Production checklist

**Owner:**
- [ ] Live site opens on phone + desktop; reel plays wide with full frame visible
- [ ] All four themes checked — contrast correct, icons visible in each
- [ ] Project filters tested; every live/repository link opens the right destination
- [ ] About → Website set to the live URL on this repository
- [ ] README renders correctly on GitHub — headings, tables, and badges intact

**Sharing publicly:**
- [ ] Share the live link: https://mayursamak.github.io/Profile-Portfolio/
- [ ] Point collaborators to the featured build and the GitHub profile for verification

---

## 👨‍💻 Author

**Mayur Samak** — [@MayurSamak](https://github.com/MayurSamak)

> CSE Cyber Security Student | Full-Stack Developer | Cybersecurity Explorer | AI & Automation Builder | Creator of Smart Tools & Modern Web Apps

| Link | Address |
|---|---|
| Portfolio | https://mayursamak.github.io/Profile-Portfolio/ |
| GitHub profile | https://github.com/MayurSamak |
| Wi-Fi Fix repository | https://github.com/MayurSamak/WIFI-Fix |
| Wi-Fi Fix live app | https://wifi-fix-dns.netlify.app |
| Jarvis live | https://jarvisbyms.netlify.app |

## 📄 License

Personal portfolio — code structure may be referenced for learning; content, branding, and media belong to Mayur Samak.

---

*Profile Portfolio — real builds, presented properly. Built in public, shipped, not promised.* 👨‍💻
