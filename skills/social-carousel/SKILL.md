---
name: social-carousel
description: Research trending topics and design portrait social carousels and slideshows (LinkedIn PDF carousels, Instagram carousels, X portrait image posts, TikTok Photo Mode) using GenPPT. Use when the user asks for a social carousel, slideshow post, or trending topic ideas for visual posts.
---

# Create Social Carousels and Visual Slideshows with GenPPT

Use this skill when the user wants a multi-slide social post: a LinkedIn PDF carousel, Instagram carousel, X portrait slideshow, TikTok Photo Mode deck, or trending topic ideas to turn into slides.

Explicit user instructions always take priority over the defaults below (including aspect ratio, slide count, visual style, and tone).

## Aspect Ratio Guide

Match the user's target platform unless they specify another ratio:

- **LinkedIn PDF carousel, Instagram feed carousel, X portrait post:** `"4:5"` (or `"3:4"` for taller posters; X supports up to 20 images).
- **TikTok Photo Mode, Instagram Reels or Stories:** `"9:16"`.
- **Square post:** `"1:1"`.
- **Pinterest:** `"2:3"`.

## Workflow

### 1. Discover topics when the user wants ideas

- If the user asks what is trending today or wants post ideas, call `genppt_hot_topics` with optional `tag` (such as `"ai"`, `"tech"`, or `"business"`) and `limit` (`1-8`).
- Present the returned topics concisely and let the user pick an angle before generating a deck, unless they asked you to pick one automatically.

### 2. Draft concise, visual slides and render

- Write `4-10` focused slides (or the exact count the user asked for, up to `25`):
  - Slide 1: bold 4-8 word cover headline with no subtitle paragraph.
  - Remaining slides: one crisp headline and at most one short supporting sentence. One idea per slide, no repeated numbers, no em dashes.
  - Give every slide concrete visual direction in `visual`, plus `screenshotUrl` (live public webpage), `imageUrl` (user-provided image), or `unsplashQuery` (real photo scene) where appropriate. Never fabricate image URLs.
- Call `genppt_create_slideshow` with `title`, `thesis`, `aspectRatio`, optional `artDirection`, and `slides[]`.

### 3. Inspect, revise, and export

- Wait with `genppt_get_deck({ deckId, waitSeconds: 30 })` until `phase` is `ready`.
- Show the finished slides and `studioUrl`.
- Use `genppt_revise_slides` if the user wants changes to specific slide numbers.
- Export in the right deliverable format via `genppt_export_deck({ deckId, format, sendEmail: false })`:
  - `"pdf"` for LinkedIn document carousels.
  - `"images"` for a ZIP of individual slide PNGs (Instagram, X, TikTok).
  - `"pptx"` if the user also wants a PowerPoint deck.

## Boundaries

- Do not read local files from disk paths; ask for pasted text or public `https://` URLs.
- Do not attempt purchases, plan upgrades, or billing checkout actions. For plan details, point users to `https://genppt.com/pricing`.
- Never claim a post has been published to LinkedIn, X, Instagram, or TikTok; GenPPT creates and exports slide decks only.
