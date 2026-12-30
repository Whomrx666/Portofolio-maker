# Portofolio maker v3.3
![portfolio builder preview](Portofolio-maker.jpg)

<p align="center">
  <strong>Cyberpunk Edition – Interactive HTML Portfolio Generator & Server</strong><br>
  <em>"Build your digital identity. Deploy it in seconds." – Mr.X</em>
</p>

## Introduction
**Portofolio maker v3.3** is an interactive, terminal-based HTML portfolio generator and preview server built for developers, freelancers, and security researchers. It lets you create a modern, fully responsive personal portfolio page through a guided 6-step wizard—complete with profile photo, skills cards with emojis, featured projects, testimonials/certificates, contact links, and 6 social media platforms with inline SVG icons. It includes **10 unique themes**, **10 backgrounds**, custom header images, local Base64 image embedding, and a built-in **Localhost & Public HTTPS Server** (`localhost.run` SSH tunnel, no token required). Runs smoothly on **Termux (Android)**, Linux, Windows, and macOS—**no root required**.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python openssh -y
$ git clone https://github.com/Whomrx666/Portofolio-maker.git
$ cd Portofolio-maker
$ python3 install.py
```

## Run manually
```bash
$ python3 portofolio.py
```

> **Note:** `openssh` is required only if you want to use the **Public HTTPS (localhost.run)** server option. All HTML generation and local server features work with standard Python 3.

## Features
- **Interactive 6-Step Portfolio Wizard** – Guided prompts for basic info, skills, projects, certificates, contact/social media, and appearance.
- **10 Unique Professional Themes** – Minimal Light, Dark Pro, Ocean Blue, Forest Green, Rose Gold, Sunset Orange, Midnight Purple, Cyberpunk Neon, Tech Noir, and Mono Chrome.
- **10 Background Styles** – Solid, gradients, animated rainbow, dark night sky, warm sunrise, ocean waves, cyberpunk grid, minimal dot pattern, neon cityscape, and elegant dark.
- **Full-Width Adaptive Terminal Box Engine** – ANSI-aware, Unicode/wcwidth-aware box borders and truncation that dynamically adapt to terminal width.
- **Inline SVG Social & Contact Icons** – Built-in vector icons for Instagram, Facebook, X/Twitter, TikTok, Telegram, WhatsApp, Email, LinkedIn, GitHub, and Website.
- **Smart Image Handling** – Automatically embeds local images as Base64 data URIs or uses remote HTTPS URLs.
- **Skills Card Design** – Colorful skill cards with 20 selectable emojis and hover tooltips.
- **Custom Header Background** – Optional custom local/URL image for the hero header.
- **Responsive & Modern HTML Output** – Mobile-friendly CSS (`clamp()`, CSS Grid, media queries), typewriter effect on the name, smooth scrolling, and scroll-reveal animations.
- **Localhost Preview Server** – Serves your generated portfolio on `http://localhost:8000` (auto-detects busy ports and avoids `os.chdir` pollution).
- **Public HTTPS Tunnel Server** – Instantly shares your portfolio via `localhost.run` SSH reverse tunnel (no account or token needed) with proper `Ctrl+C` cleanup.
- **Universal Help System** – Type `help` or `?` at any prompt or the main menu for the complete usage guide.
- **Custom Save Location & Filename** – Choose any destination folder (e.g., `/sdcard/Download`) and `.html` filename.
- **v3.3 Bugfix Pack** – Main menu handles `help`/`?`, fixed subtitle variable shadowing, non-polluting server functions, clean tunnel signal handling, and HTML attribute URL escaping.
- **Termux Optimized** – Lightweight, pure Python standard library, works without root.

## Main Menu Options
| #  | Option | Description |
|----|--------|-------------|
| 1  | Start Builder | Launch the interactive 6-step portfolio creation wizard |
| 2  | Help (Complete Guide) | Display full field-by-field guide and server instructions |
| 3  | About | View version, features, and author information |
| 4  | Exit | Quit with cyberpunk exit animation |

## Builder Steps & Modules
| Step | Module | Fields & Options |
|------|--------|------------------|
| 1/6 | Basic Information | Full Name (default: `Portfolio`), Title/Profession (default: `Professional`), Location, Short Description, Profile Photo (local path or URL) |
| 2/6 | Skills | Number of skills (`0` to skip), Skill name, Emoji picker (`1–20` options or default) |
| 3/6 | Projects | Number of projects (`0` to skip), Title, Short Description, Role, Link (GitHub/Live/Demo), Thumbnail image |
| 4/6 | Testimonials / Certificates | Number of entries (`0` to skip), Quote, Giver's Name (default: `Anonymous`), Position/Company |
| 5/6 | Contact & Social Media | Email, LinkedIn URL, GitHub URL, Website/Blog URL, Instagram, Facebook, X/Twitter, TikTok, Telegram, WhatsApp (username or number) |
| 6/6 | Customize Appearance | Select Theme (`1–10`), Select Background (`1–10`), Optional Custom Header Background Image |
| 6.5/6 | Save File | Destination folder (e.g., `/sdcard/Download`), Filename (must end with `.html`) |

## Themes Overview
| #  | Theme Name | Font Family | Style Highlights |
|----|------------|-------------|------------------|
| 01 | Minimal Light | Inter | Clean blue accents, soft hover lift, subtle borders |
| 02 | Dark Pro | Fira Sans | Slate dark cards, neon blue glow on hover |
| 03 | Ocean Blue | Plus Jakarta Sans | Glassmorphism cards, animated wave header |
| 04 | Forest Green | Nunito | Organic asymmetrical border radius, offset shadows |
| 05 | Rose Gold | Quicksand | Frosted glass cards, rose gradients |
| 06 | Sunset Orange | Lato | Warm borders, tilted hover effect, uppercase buttons |
| 07 | Midnight Purple | Raleway | Violet shadows, gradient skill tags |
| 08 | Cyberpunk Neon | Orbitron | Clipped cyber corners, glitch title animation, cyan/pink neon |
| 09 | Tech Noir | IBM Plex Mono | Terminal style (`> `, `[ ]`, `~/`), hard offset shadows |
| 10 | Mono Chrome | Space Mono | Brutalist black/white borders, bold uppercase typography |

## Backgrounds Overview
| #  | Background Name | Description |
|----|-----------------|-------------|
| 01 | Solid Light Gray | Clean `#f0f0f0` background |
| 02 | Gradient Blue→Purple | Fixed diagonal blue-purple gradient |
| 03 | Animated Rainbow | Smooth 15s animated multi-color gradient |
| 04 | Dark Night Sky | Deep `#0f172a` dark background |
| 05 | Warm Sunrise | Fixed yellow-to-orange gradient |
| 06 | Ocean Waves | Fixed sky-blue to teal gradient |
| 07 | Cyberpunk Grid | Dark background with pink neon grid overlay |
| 08 | Minimal Dot Pattern | Light background with subtle radial dots |
| 09 | Neon Cityscape | Fixed dark purple/blue sci-fi gradient |
| 10 | Elegant Dark | Fixed charcoal-to-slate gradient |

## Preview Server Options
After generating your HTML file, you can launch a built-in preview server:

| #  | Server Type | Description |
|----|-------------|-------------|
| 1  | Localhost | Runs locally at `http://localhost:8000/<filename>` (auto-switches port if busy) |
| 2  | Public HTTPS | Creates a shareable `https://*.lhr.life` URL via `localhost.run` SSH tunnel (no token needed) |

- Press `Ctrl+C` to stop the server safely—SSH tunnel and temporary log files are automatically cleaned up.

## Instructions
1. **Install** dependencies using the commands above.
2. **Run** `python3 portofolio.py` to start the builder.
3. **Choose option `1`** from the main menu to start the 6-step wizard (type `help` or `?` anytime for guidance).
4. **Fill in your details** – Press Enter to skip optional fields; enter local file paths or HTTPS URLs for images.
5. **Select theme & background** – Pick numbers from `1–10` for both.
6. **Save the HTML file** – Specify the destination folder and a `.html` filename (e.g., `/sdcard/Download/portfolio.html`).
7. **Start preview server (optional)** – Choose `y`, then select Localhost (`1`) or Public HTTPS (`2`) to preview and share your portfolio immediately.
8. **Deploy** – Use the generated single-file `.html` on GitHub Pages, Netlify, Vercel, or any static hosting.

## Observation
This tool is intended for **personal and educational portfolio creation purposes only**. All generated HTML files and preview servers are under your control; ensure you only share public tunnels or server links intentionally. The author assumes no responsibility for misuse, exposed local files during active server sessions, or any legal consequences arising from the use of this tool.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)<br>
[![Bot](https://img.shields.io/badge/BOT-VISIT-red?style=for-the-badge&logo=probot)](https://whomrx-bot.pages.dev)<br>
[![Market](https://img.shields.io/badge/MARKET-VISIT-red?style=for-the-badge&logo=shopify)](https://whomrx-market.pages.dev)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Portfolio%20Builder-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>