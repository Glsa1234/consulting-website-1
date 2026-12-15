# consulting-website-1
Consulting website

A static, single-page site for an independent consulting business. There is no build step and no dependencies.

## Files

- `index.html`: all page content (hero, services, testimonial, contact footer)
- `styles.css`: all styling; the palette lives in the `:root` variables at the top
- `vercel.json`: clean URLs and basic security headers

## Before going live

Replace every bracketed placeholder in `index.html` (`[Your Name]`, the testimonial, email, phone, city), then delete the `noindex` meta tag so search engines can index the site.

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import this repository.
2. Leave **Framework Preset** as **Other**. Leave Build Command and Output Directory empty (Vercel serves the repo root as static files).
3. Deploy. Every push to `main` redeploys automatically.

## Preview locally

```
npx serve .
```
