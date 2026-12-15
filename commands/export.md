---
description: Export an existing GenPPT presentation to PowerPoint (.pptx), native Editable PowerPoint, PDF, or slide images
argument-hint: "[deck-id or search term] [pptx|editable_pptx|pdf|images]"
---

# Export a GenPPT Deck

Export the requested GenPPT deck: `$ARGUMENTS`

1. If a deck UUID was provided, use it directly. Otherwise call `genppt_list_decks` (passing any search term) and pick the matching ready deck (or ask the user if multiple match).
2. Verify the deck phase is `"ready"` via `genppt_get_deck(deckId)`. If still rendering, wait with `waitSeconds: 45`.
3. Call `genppt_export_deck(deckId, format)` defaulting to `"pptx"` unless `"editable_pptx"`, `"pdf"`, or `"images"` was requested.
4. Return the download link (`downloadUrl`), filename, and GenPPT Studio URL. If `"editable_pptx"` returns `status: "started"`, note that the native Editable PowerPoint build takes 5 to 10 minutes and can be retrieved by calling `genppt_export_deck(deckId, "editable_pptx")` again once ready.
