---
description: Export an existing GenPPT presentation to PowerPoint (.pptx), PDF, or slide images
argument-hint: [deck-id or search term] [pptx|pdf|images]
---

# Export a GenPPT Deck

Export the requested GenPPT deck: `$ARGUMENTS`

1. If a deck UUID was provided, use it directly. Otherwise call `genppt_list_decks` (passing any search term) and pick the matching ready deck (or ask the user if multiple match).
2. Verify the deck phase is `"ready"` via `genppt_get_deck(deckId)`. If still rendering, wait with `waitSeconds: 45`.
3. Call `genppt_export_deck(deckId, format)` defaulting to `"pptx"` unless `"pdf"` or `"images"` was requested.
4. Return the download link (`downloadUrl`), filename, and GenPPT Studio URL. Mention that paid plans can also generate an Editable PowerPoint with native text boxes from the Export menu in Studio.
