---
description: Generate a designed LinkedIn, Instagram, or TikTok carousel deck via GenPPT MCP
argument-hint: "[platform: linkedin|instagram|tiktok] [topic or thread]"
---

# Create a Social Carousel with GenPPT

Create a swipeable carousel for: `$ARGUMENTS`

1. Pick the platform aspect ratio and export format:
   - LinkedIn: `aspectRatio: "1:1"` (or `"4:5"`), export `format: "pdf"`
   - Instagram: `aspectRatio: "4:5"`, export `format: "images"`
   - TikTok: `aspectRatio: "9:16"`, export `format: "images"`
   - X portrait thread: `aspectRatio: "4:5"`, export `format: "images"`
2. Write 6 to 10 crisp slides (Slide 1 bold 4 to 8 word hook, one takeaway per slide, closing CTA on the final slide, zero em dashes, real visual proof on every slide).
3. Call `genppt_create_slideshow` with the chosen `aspectRatio` and `autoRender: true`.
4. Poll `genppt_get_deck(deckId, waitSeconds: 45)` until `phase === "ready"`, then call `genppt_export_deck` with the platform's export format.
5. Share the download URL, slide image URLs, and GenPPT Studio link.
