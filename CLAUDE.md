# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

R33 is a static website for a Lithuanian investment company (R33) that focuses on two primary investment areas:
- Real estate development (nekilnojamasis turtas)
- AI data center infrastructure (duomenų centrai)

The site is in Lithuanian and uses a dark theme with gold accents (--gold-color: #daa520).

## Architecture

**Structure:**
- `index.html` - Main landing page with hero section, investment directions, and splash animations
- `nt.html` - Real estate (Nekilnojamasis turtas) detail page
- `duomenu.html` - Data centers (Duomenų centrai) detail page
- `styles.css` - Single global stylesheet with CSS custom properties
- `img/` - Contains logo (R33transparent.png) and favicon assets
- `video/` - Contains video file (m_video.mkv) and instructions (instrukcija.docx)
- `.well-known/` - SSL/TLS certificate validation directory

**Server Configuration:**
- `.htaccess1` - Apache rewrite rules for HTTPS redirection
- `.user.ini` - PHP configuration with open_basedir restriction
- `robots.txt` - Search engine crawling rules (10-second crawl delay)

## Design System

**Color Palette (CSS variables in styles.css:1-9):**
- Primary background: `#121212` (very dark grey)
- Secondary background: `#1a1a1a` (slightly lighter)
- Gold accent: `#daa520` (primary brand color)
- Gold hover: `#c7941d`
- Text light: `#e0e0e0`
- Text muted: `#888`

**Key UI Patterns:**
- `.giant-logo` - Large 300px logo for main page (responsive: 200px tablet, 150px mobile)
- `.mini-logo` - Compact 80px logo for subpages
- `.splash-text` - Animated text effect (keyframe animation at styles.css:70-83)
- `.featured-item` - Card component with gold border and hover lift effect
- `.investment-link` - Clickable investment cards linking to detail pages

**Responsive Breakpoints:**
- Desktop: Default styles
- Tablet: 991.98px (styles.css:432)
- Mobile: 767.98px (styles.css:447)
- Small mobile: 575.98px (styles.css:476)

## Page Structure

All pages share:
- Bootstrap 5.3.0-alpha1 (CDN)
- Font Awesome 6.0.0-beta3 icons
- Sticky header with gold bottom border
- Footer with contact info (Mėnulio g. 7, Vilnius) and social media placeholders
- Copyright: "© 2025 R33. Visos teisės saugomos."

**Navigation Flow:**
- index.html → nt.html (via investment card link at index.html:75)
- index.html → duomenu.html (via investment card link at index.html:86)
- Both subpages → index.html (via mini-logo link and "Grįžti į pagrindinį puslapį" button)

## Deployment

This is a static site hosted on Apache (likely on a Lithuanian hosting provider based on .user.ini path `/home/drareu/domains/r33.lt`).

**Deployment requirements:**
- Apache with mod_rewrite enabled
- HTTPS certificate (configured via .htaccess1)
- No build process or dependencies required

**To deploy changes:**
1. Edit HTML/CSS files directly
2. Upload modified files to server via FTP/SFTP
3. No compilation or build step needed

## Common Modifications

**Updating contact information:**
- Footer contact block appears in all three HTML files (index.html:121-126, nt.html:119-124, duomenu.html:119-124)
- Must be updated in all three files to maintain consistency

**Adding new investment section:**
1. Add new HTML page following the pattern of nt.html or duomenu.html
2. Add investment card link in index.html details-section (index.html:73-97)
3. Ensure mini-logo links back to index.html
4. Include consistent footer

**Modifying theme colors:**
- Edit CSS custom properties in styles.css:1-9
- Gold color (`--gold-color`) is the primary brand color used throughout

**Animation adjustments:**
- Splash text animation defined at styles.css:70-83
- Staggered delays via animation-delay on h1.splash-text (0.3s) and p.splash-text (0.6s)
