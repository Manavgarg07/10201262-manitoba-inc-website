# 10201262 Manitoba Inc — Vercel Deployment Guide

This project is a self-contained static website configured for zero-build deployment on **Vercel** (and compatible with any static host).

## Included Files
- `index.html` — Complete landing page (inline CSS, inline JS, inline SVG graphics & favicon, SEO/Open Graph tags, LocalBusiness JSON-LD, responsive layout, testimonials carousel, quote form, and policy modals).
- `vercel.json` — Vercel configuration (`cleanUrls`, `trailingSlash`, and HTTP security headers).
- `404.html` — Branded fallback page for missing routes.
- `robots.txt` — Search engine indexing rules.

## Pre-Deployment Checklist
1. **Temporary Email (`dispatch@10201262manitobainc.ca`):**
   Search and replace `dispatch@10201262manitobainc.ca` in `index.html` whenever you want to switch to a permanent email inbox.
2. **Quote Form on Vercel:**
   Submitting the quote form validates all fields and opens a summary card with 1-click **Send via WhatsApp** (`+1 431 588-8851`), **Send via Email**, and **Copy Summary** buttons out of the box.
   - To also deliver form submissions silently via email/webhook on Vercel, paste a Formspree or Web3Forms endpoint into `data-endpoint="https://..."` on `<form id="request_trail_form">` in `index.html`.

## Deploy to Vercel
- **Option 1 — Vercel CLI:**
  ```bash
  npm i -g vercel
  vercel --prod
  ```
- **Option 2 — GitHub + Vercel Dashboard:**
  1. Push this folder to a GitHub repository.
  2. Go to https://vercel.com/new and import the repository.
  3. Leave **Framework Preset** as `Other` and **Build Command** empty, then click **Deploy**.
