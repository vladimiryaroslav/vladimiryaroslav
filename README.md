<div align="center">

# Xryn

**Vladimir Yaroslav** — developer & digital creator

Co-Owner · Head of Development · Head of AI Technologies and Systems  
@ [**SOAX Labs**](https://github.com/soax-labs)

[![Website](https://img.shields.io/badge/xryn.site-070b14?style=for-the-badge&logo=vercel&logoColor=white)](https://xryn.site)
[![SOAX Labs](https://img.shields.io/badge/SOAX_Labs-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/soax-labs)

</div>

---

I build tools that sit close to the metal — native Windows software in C++17, network utilities and automation in Python, and web front ends in TypeScript and React. No Electron shells, no telemetry, and no dependencies that don't earn their place.

At **[SOAX Labs](https://github.com/soax-labs)** I'm Co-Owner, leading development and the AI technologies and systems side of the company.

---

## Featured projects

### [Vortex](https://github.com/vladimiryaroslav/Vortex) — native Windows game launcher

`C++17` · `Win32` · `Direct2D` · `DirectWrite` · `MIT`

Scans every drive for the games you already own and brings them into one library, regardless of which storefront installed them.

- **Discovery** — Steam libraries on any drive, Epic manifests, GOG / EA / Ubisoft registry entries, Riot / Battle.net / Amazon folders, and plain `Games` folders
- **Executable heuristics** for loose folders — picks `cs2.exe` over `vconsole2.exe`, `HITMAN3.exe` over a mod tool
- **Correct launches** — `steam://rungameid/…` and Epic URIs when the store owns the game, `CreateProcess` otherwise
- **A real library** — cover-art grid, search, store filters, favourites, hidden games, manual entries, custom covers
- **Honest Xbox detection** — detected and flagged, never added to the library as a broken entry
- **One executable** — no Electron, no web runtime, no third-party libraries, no installer, no telemetry

### [xryn.site](https://github.com/vladimiryaroslav/xryn.site) — personal site

`TypeScript` · `React 18` · `Vite` · `Framer Motion`

My home on the internet. A dark, quiet corner of the web with snow on it — projects, experiments with old hardware, and whatever I'm building next.

**[→ xryn.site](https://xryn.site)**

### [Home Network Monitor](https://github.com/vladimiryaroslav/Home-Network-Monitor) — LAN scanner + dashboard

`Python` · `React` (prebundled) · `zero dependencies`

A lightweight tool that discovers every device on your local network and serves a live dashboard. A Python-only backend runs a best-effort `/24` ping sweep, resolves hostnames and reads the ARP table every 30 seconds; the React SPA is prebundled and served straight from the same process. `python server.py` → `localhost:8000`.

### [WebShare](https://github.com/vladimiryaroslav/webshare-localhost-gui) — local web host GUI

`Python` · `PyQt5`

One-click local or LAN web server with a dark UI. Pick a file or folder, choose **Localhost** or **Global Network**, and it serves it and opens your browser — for previewing projects, testing on your phone, or quick LAN sharing.

---

## More in the lab

| Project | What it is | Stack |
| --- | --- | --- |
| [**Vladimir**](https://github.com/vladimiryaroslav/Vladimir) | The original portfolio site — glassmorphism, particle hero, dark/light toggle | React · Vite · Framer Motion |
| [**Kali Linux Cheat Sheet**](https://github.com/vladimiryaroslav/Kali-Linux-Cheat-Sheet) | Practical penetration-testing reference — recon, enumeration, packet inspection | Docs |
| [**Home Network Guide**](https://github.com/vladimiryaroslav/Home-Network-Guide) | How to monitor, troubleshoot and secure a home network — from beginner to home lab | Docs |
| [**Python Ping Pong**](https://github.com/vladimiryaroslav/Python-Pingpong-Game) | Smooth 60 FPS pong in a single file | Python · pygame |
| [**GameHub**](https://github.com/vladimiryaroslav/GameHub) | Ad-free browser game hub in one HTML file | HTML |
| [**Christmas College Project**](https://github.com/vladimiryaroslav/Christmas-College-Project) | Festive product landing page for a Santa table-tennis set | HTML · CSS · JS |
| [**Vencord Background**](https://github.com/vladimiryaroslav/Vencord-Background) | Custom background artwork for Vencord | Image |

---

## Languages & depth

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Win32](https://img.shields.io/badge/Win32_API-0078D6?style=flat-square&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyQt5](https://img.shields.io/badge/PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

Rough read of where I actually sit with each — based on what's been shipped in the repos above, not a résumé claim.

| Language | What I've shipped with it | Rough depth |
| --- | --- | --- |
| **C++** · C++17, Win32, Direct2D | Vortex — ~160 KB of native source, one executable | `████████▌░` ~85% · advanced |
| **Python** | WebShare (PyQt5 GUI), Home Network Monitor backend, pygame | `████████░░` ~80% · advanced |
| **HTML** | Landing pages, single-file sites, GameHub | `████████░░` ~80% · strong |
| **TypeScript** | xryn.site — React 18 + Vite, strict TS | `███████▌░░` ~75% · proficient |
| **JavaScript** | Vladimir portfolio (React), Home Network Monitor dashboard | `███████▌░░` ~75% · proficient |
| **CSS** | Hand-rolled layouts, glassmorphism, animation | `███████▌░░` ~75% · proficient |

<sub>Toolbelt extras: Batch (`build.bat`), GitHub Actions YAML, Markdown.</sub>

---

<div align="center">

**Find me:** [xryn.site](https://xryn.site) · [GitHub](https://github.com/vladimiryaroslav) · [SOAX Labs](https://github.com/soax-labs)

</div>
