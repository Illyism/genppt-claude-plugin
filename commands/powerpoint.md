---
description: Generate a designed 16:9 PowerPoint (.pptx) presentation from a topic, local files, or repository context via GenPPT MCP
argument-hint: "[topic, file path, or brief]"
---

# Create a PowerPoint Deck with GenPPT

Create a designed widescreen (`16:9`) PowerPoint presentation for: `$ARGUMENTS`

Follow these steps:

1. Check context first. If `$ARGUMENTS` references local files, code, docs, or URLs, read them so every claim and number is verified. If `$ARGUMENTS` is empty, ask the user for the topic, audience, and target slide count (default 8 slides).
2. Check account readiness with `genppt_account_status` if you have not checked in this session.
3. Choose the right GenPPT workflow:
   - When you gathered detailed context from files, repo code, or research: design an 8 to 10 slide outline (clear cover on Slide 1, one idea per slide, real `screenshotUrl` / `imageUrl` / `unsplashQuery` visual proof, clean `artDirection`, zero em dashes) and call `genppt_create_slideshow` with `aspectRatio: "16:9"` and `autoRender: true`.
   - When the user gave a broad topic or website URL: call `genppt_create_deck` with `aspectRatio: "16:9"`, wait for `concepts_ready` via `genppt_get_deck(deckId, waitSeconds: 45)`, show the concept preview, and call `genppt_generate_slides(deckId)`.
4. Wait for full slide rendering with `genppt_get_deck(deckId, waitSeconds: 45)` until `phase` is `"ready"`.
5. Export to PowerPoint with `genppt_export_deck(deckId, format: "pptx")`.
6. Return:
   - The PowerPoint `.pptx` download link (`downloadUrl`)
   - The live GenPPT Studio link (`https://genppt.com/deck/<deckId>`) for edits or Editable PowerPoint export
   - Slide-by-slide summary and offer to revise any individual slide via `genppt_revise_slides`.
