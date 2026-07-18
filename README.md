# Aloeli — Mobile Skincare & Beauty Website

A single-page marketing website for **Aloeli** (*"Skin. Glow. Soul."*), a mobile
esthetician business offering facials, brow design, waxing, cavitation treatments,
and nail services — booked to come to the client.

**Live site:** [add your deployed URL here, e.g. https://aloeli.netlify.app]

---

## What this is

I scoped, designed, and built this site end-to-end using **Claude**. It's a fully
responsive, single-file landing page that covers the brand story, service menu,
an "About Nicole" section, differentiators (clean & cruelty-free, one client at a
time, comes-to-you), client testimonials, and a call-to-action to book.

## How I built it

- **Tooling:** written with Claude — I directed the structure, copy, layout, and
  visual direction through iteration, and used Claude to generate and debug the
  HTML/CSS.
- **Stack:** a single self-contained `index.html` (HTML + CSS in one file). No build
  step, no framework, no dependencies to install.
- **Type & assets:** typography from Google Fonts (DM Serif Display + DM Sans); the
  Aloeli logo is embedded directly in the file as a base64 image, so the whole site
  ships as one portable file.

## Run it locally

Open `index.html` in any browser — that's it. No install required.

## Deploy

- **Netlify Drop:** drag `index.html` onto https://app.netlify.com/drop for an
  instant live URL.
- **GitHub Pages:** push this repo, then Settings → Pages → Source: `main` branch.

## What I'd do differently next time

- Split the logo into an external optimized asset (WebP) instead of embedding it,
  to cut page weight and improve load time.
- Wire the "Book" call-to-action to a real booking flow (a form → email/calendar)
  instead of a placeholder link.
- Add basic accessibility passes (alt text on decorative images, focus states,
  color-contrast checks) and simple SEO meta tags.
- Introduce a lightweight way for Nicole to update services/prices without editing
  HTML — a small JSON file or a no-code CMS.

---

*Built by Ariel Collesso with Claude.*
