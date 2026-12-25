# Vaibhav Agarwal — Personal Portfolio Website

<div align="center">

[![Live Portfolio](https://img.shields.io/badge/Live_Portfolio-38bdf8?style=for-the-badge&logo=vercel&logoColor=black)](https://my-portfolio-hazel-eta-97.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-vaibhavagarwal46-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vaibhavagarwal46)

**Self-contained, responsive portfolio with refined Space Grotesk / Plus Jakarta Sans typography, real embedded gameplay videos & artwork for live games, Softpro India A+ internship certificate viewer, and built-in PDF resume download.**

</div>

## Live Deployed Projects

| Project | Category | Live Link |
|---|---|---|
| **Ragdoll Archer: Rooftop Duel** | HTML5 Physics Game | [Play Live](https://ragdollarcher-rooftopduel.vercel.app/) |
| **Level Troll** | 50-Level Rage Platformer | [Play Live](https://level-troll-mastery.netlify.app/) |
| **Chrono-Core: Gravity Sling** | Arcade Physics Game | [Play Live](https://gravity-sling.vercel.app/) |
| **Gesture Control Website** | MediaPipe Computer Vision | [Launch Live](https://gesture-control-website.netlify.app/) |

## Highlights

- **Real Embedded Media on Live Projects Only** — Real gameplay videos (`Level Troll`, `Chrono-Core: Gravity Sling`), real cover art (`Ragdoll Archer`), and clickable gameplay screenshots embedded directly inside `index.html` for universal playback on every browser and device. Non-live repositories use clean typography-first cards with zero images.
- **Refined Executive Typography & Light/Dark Themes** — Powered by `Space Grotesk`, `Plus Jakarta Sans`, and `JetBrains Mono` with a persistent `Light` / `Dark` switcher.
- **Experience, Resume & Certifications** — Softpro India Software Development Internship (`Jul – Aug 2025`, `A+ Grade`, `SPI/ST/2025/392`) with zoomable certificate preview, embedded PDF resume viewer/downloader, and TCS iON, Accenture, and IBM SkillsBuild certifications.

## MongoDB Atlas Contact Form Setup (Vercel)

1. **MongoDB Atlas → Network Access**: Add IP Address `0.0.0.0/0` (Allow Access from Anywhere) so Vercel serverless functions can connect.
2. **Vercel → Project Settings → Environment Variables**: Add:
   - `MONGODB_URI` = `mongodb+srv://vaibhavagarwal478_db_user:<YOUR_REAL_PASSWORD>@cluster0.vl3bbsj.mongodb.net/portfolio?retryWrites=true&w=majority`
   - *(Optional)* `MONGODB_DB` = `portfolio`
3. **Push & Redeploy**: Upload `index.html`, `package.json`, `api/contact.js`, and `.gitignore` to your GitHub repo. Every contact form submission is saved automatically to `portfolio.messages`.
