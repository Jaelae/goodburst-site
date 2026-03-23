# GOODBURST — goodburst.com

Web design & logo design agency site. Single-page static site ready for Cloudflare Pages deployment.

## Project Structure

```
goodburst-site/
├── public/             ← Deploy this directory
│   ├── index.html      ← Full single-page site (HTML/CSS/JS inline)
│   ├── favicon.svg     ← Starburst favicon
│   ├── robots.txt      ← SEO crawl directives
│   ├── sitemap.xml     ← Sitemap for search engines
│   ├── _headers        ← Cloudflare security/cache headers
│   └── _redirects      ← www → apex redirect
└── assets/
    └── goodburst-logo.svg  ← Standalone logo file for external use
```

## Deployment — Cloudflare Pages

### 1. Create GitHub Repo

```bash
cd goodburst-site
git init
git add .
git commit -m "Initial GOODBURST site"
git remote add origin git@github.com:Jaelae/goodburst-site.git
git branch -M main
git push -u origin main
```

### 2. Cloudflare Pages Setup

1. Log into Cloudflare → **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**
2. Select the `goodburst-site` repo
3. Configure build:
   - **Build command:** *(leave blank — static site, no build needed)*
   - **Build output directory:** `public`
4. Deploy

### 3. Custom Domain

1. In Cloudflare Pages project → **Custom domains** → Add `goodburst.com`
2. Since goodburst.com is already on Cloudflare, the CNAME will auto-configure
3. SSL is automatic via Cloudflare

### 4. DNS (if needed)

Ensure Cloudflare DNS has:
- `CNAME` → `goodburst.com` → `goodburst-site.pages.dev` (Proxied)
- `CNAME` → `www` → `goodburst-site.pages.dev` (Proxied)

### 5. Email (MX Record)

If using email forwarding to jleydon@outlook.com (same as jaelae.com):
- `MX` → `goodburst.com` → priority `10` → (your mail handler)
- Or set up Cloudflare Email Routing → forward `info@goodburst.com` → `jleydon@outlook.com`

## Contact Form

The contact form currently submits to Formspree (`https://formspree.io/f/xpwzgvqk`).

**To set up your own form endpoint:**

1. Go to [formspree.io](https://formspree.io) and create a free account
2. Create a new form, set notification email to `info@goodburst.com`
3. Copy your form ID (e.g., `f/xyzabc123`)
4. Replace the form action URL in `index.html`:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```

**Alternative — Cloudflare Email Routing only (no form service):**
Replace the `<form>` action with `mailto:info@goodburst.com` if you want zero third-party dependency (less smooth UX but zero cost).

## Tech Stack

- Pure HTML/CSS/JS (no framework, no build step)
- Google Fonts: Sora, Outfit, JetBrains Mono
- Cloudflare Pages hosting
- Formspree contact form
- SVG logo and favicon

## Color Palette

| Token        | Hex       | Usage                    |
|-------------|-----------|--------------------------|
| Purple      | `#7C3AED` | Primary accent           |
| Pink        | `#EC4899` | Secondary accent         |
| Orange      | `#F97316` | Tertiary accent          |
| Yellow      | `#FBBF24` | Highlight / logo text    |
| Hot Pink    | `#F472B6` | Logo "BURST" start       |
| Dark BG     | `#0F0B1A` | Page background          |
| Card BG     | `#1A1127` | Card surfaces            |
| Light Text  | `#F8F5FF` | Headings                 |
| Muted Text  | `#A78BFA` | Body / secondary text    |
