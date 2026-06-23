<div align="center">

# 🚀 Anant Chauhan — Personal Portfolio

### AI/ML Developer · Frontend Developer · B.Tech CSE @ COER University

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-Visit_Portfolio-8b5cf6?style=for-the-badge)](https://coder-anant.github.io)
[![GitHub](https://img.shields.io/badge/GitHub-chauhan--anant-181717?style=for-the-badge&logo=github)](https://github.com/chauhan-anant)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-anant--chauhan0071-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/anant-chauhan0071)
[![Email](https://img.shields.io/badge/Email-chauhananant32@gmail.com-EA4335?style=for-the-badge&logo=gmail)](mailto:chauhananant32@gmail.com)

</div>

---

## 📸 Preview

> A dark-themed, interactive portfolio with a 3D constellation canvas background, glassmorphism cards, typing animation, and smooth scroll-reveal effects.

---

## ✨ Features

- **🌌 3D Interactive Background** — Canvas-based constellation with mouse-parallax interaction and real-time particle depth simulation
- **🪟 Glassmorphism UI** — Frosted glass cards with mouse-tracking radial glow and 3D tilt effect
- **⌨️ Typing Animation** — Role cycler: AI/ML Developer → Web Developer → Frontend Developer → Problem Solver
- **📜 Scroll Reveal** — Intersection Observer-based animated section entries with staggered delays
- **🖼️ Dynamic Certificate Manager** — Add, view (lightbox), and delete certificates at runtime; persisted in `localStorage`
- **📷 Profile Photo Upload** — Upload and persist a custom profile photo via `localStorage`
- **📱 Fully Responsive** — Mobile-first design with a hamburger sidebar nav for small screens
- **🌗 Ambient Glow Orbs** — Radial gradient orbs in the hero section with floating animations
- **✉️ Contact Form** — Opens the user's native mail client via `mailto:` with pre-filled subject and body
- **🔝 Back to Top** — Smooth scroll button that fades in after 500px scroll
- **🍞 Toast Notifications** — Lightweight, auto-dismiss toast system for user feedback

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Structure** | HTML5, Semantic Tags |
| **Styling** | CSS3, CSS Custom Properties, Glassmorphism, Flexbox, CSS Grid |
| **Scripting** | Vanilla JavaScript (ES6+), Canvas API, Intersection Observer API |
| **Fonts** | Google Fonts — Outfit, Plus Jakarta Sans, Space Grotesk, JetBrains Mono, Inter |
| **Icons** | Font Awesome 6.5.1 |
| **Storage** | Browser `localStorage` (certs + profile photo persistence) |
| **Animations** | CSS Keyframes, requestAnimationFrame, cubic-bezier transitions |

> **Zero dependencies. No frameworks. No build tools.** Pure HTML/CSS/JS — open `index.html` and it just works.

---

## 📁 Project Structure

```
portfolio/
│
├── index.html                     # Single-file portfolio (all CSS + JS inline)
│
└── portfolio/                     # Certificate & asset images
    ├── profile.png                # Profile photo
    ├── anthropic_claude_code.png
    ├── cisco_cybersecurity.png
    ├── cognitiveclass_python_tdd.png
    ├── google_analytics.png
    ├── ibm_data.png
    ├── tcs_mastercraft_dataplus.png
    ├── oneroadmap_ai.png
    ├── oneroadmap_data.png
    ├── enginow_iq_test.png
    ├── leap_reverse_engineering.png
    ├── csai_membership.png
    ├── unstop_stonks.png
    ├── internshala_selection.png
    └── coer_poster_contest.png
```

---

## 🚀 Getting Started

### Option 1 — Open Locally (Instant)

```bash
git clone https://github.com/coder-anant/portfolio.git
cd portfolio
# Just open index.html in your browser — no server needed
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

### Option 2 — Live Server (Recommended for Dev)

```bash
# If you have VS Code + Live Server extension
# Right-click index.html → "Open with Live Server"
```

### Option 3 — GitHub Pages (Deployed)

Push to `main` branch → Enable GitHub Pages in repo settings → Done.

---

## 🎨 Customization Guide

All personal data is in `index.html`. Here's what to update:

| Section | What to change |
|---|---|
| **Hero** | Name, bio, CGPA, stats, social links |
| **About** | Description paragraphs, education timeline cards |
| **Skills** | `skill-pill` spans inside each `.skill-category` |
| **Projects** | `.project-card` blocks — title, description, tech tags, GitHub links |
| **Certifications** | `.cert-card` blocks — `openCertLightbox('image-path', 'title')` |
| **Contact** | Email, phone, location, social links |
| **Colors** | CSS custom properties in `:root {}` at the top of `<style>` |

---

## 📊 Sections Overview

| # | Section | Description |
|---|---|---|
| 1 | **Hero** | Name, role cycler, bio, CTA buttons, social links, stats |
| 2 | **About** | Personal bio, education timeline (B.Tech, Class 12, Class 10) |
| 3 | **Skills** | Tech stack grouped by category with interactive skill pills |
| 4 | **Projects** | 4 featured projects with descriptions, tech tags, and GitHub links |
| 5 | **Certifications** | 14 verified certificates with lightbox viewer + dynamic add/delete |
| 6 | **Contact** | Contact info cards + email-linked contact form |

---

## 🏗️ Key JavaScript Modules

```
✦ Typing Animation       — Role cycler with typewriter effect
✦ Constellation Canvas   — 3D particle field with mouse interaction
✦ Scroll Reveal          — IntersectionObserver-based animations
✦ 3D Card Tilt           — Mouse-tracking perspective tilt on all cards
✦ Radial Glow Overlay    — CSS custom property tracking for card glow
✦ Certificate Lightbox   — Modal preview with keyboard (Esc) support
✦ Add Certificate Modal  — Drag & drop / URL / file upload with localStorage
✦ Profile Photo Upload   — FileReader API with localStorage persistence
✦ Contact Form           — mailto: builder with pre-filled fields
✦ Toast System           — Auto-dismiss notification queue
✦ Back To Top            — Scroll-aware visibility toggle
```

---

## 📄 Featured Projects

| Project | Description | Stack |
|---|---|---|
| 🛡️ **SafeCampus** | AI-powered campus safety & SOS emergency system | React, Flask, MongoDB, Claude API |
| 💰 **FinFlow** | Smart personal finance manager with AI insights | HTML/JS, Chart.js, Claude API, jsPDF |
| 📄 **AI Resume Screening** | Automated ATS-style resume shortlisting with NLP | Python, Flask, Scikit-learn, Pandas |
| 🎯 **Learning Path Recommender** | Adaptive AI-driven learning roadmap generator | React, Flask, MongoDB, Claude API |

---

## 🏆 Certifications (14 Total)

Anthropic Claude Code · Cisco Cybersecurity Essentials · Python TDD (IBM) · Google Analytics · Data Science Foundations (IBM) · TCS MasterCraft DataPlus · AI Fundamentals (OneRoadmap) · Data Analytics (OneRoadmap) · IQ Test (Enginow) · Reverse Engineering (LEAP) · CSAI Club Membership · Stonks Competition (Unstop) · AI Data Analytics Selection (Internshala) · Republic Day Poster Contest Winner (COER)

---

## 📬 Contact

| | |
|---|---|
| **Email** | [chauhananant32@gmail.com](mailto:chauhananant32@gmail.com) |
| **Phone** | +91 9927735915 |
| **GitHub** | [github.com/coder-anant](https://github.com/chauhan-anant) |
| **LinkedIn** | [linkedin.com/in/anant-chauhan0071](https://www.linkedin.com/in/anant-chauhan0071) |
| **Location** | Haridwar, Uttarakhand, India |

---

<div align="center">

Made with ❤️ by **Anant Chauhan** &nbsp;·&nbsp; © 2026 All Rights Reserved

*If you liked this portfolio, consider leaving a ⭐ — it helps a lot!*

</div>
