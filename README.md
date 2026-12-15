# GenPPT Plugin (Agent Plugins 1.0.0, ChatGPT, Codex, Claude Code & Claude Desktop)

Turn prompts, local files, repositories, PRDs, PDFs, and web research into designed **PowerPoint (`.pptx`)** decks, PDFs, and social carousels directly inside **ChatGPT**, **Codex**, **Claude Code**, **Claude Desktop**, and **Claude.ai**.

Powered by the remote Streamable HTTP MCP server at `https://genppt.com/mcp` with **OAuth 2.1 + PKCE + Dynamic Client Registration (DCR)** one-click sign-in, an interactive **MCP Apps** slide viewer (`ui://genppt/deck-viewer-v1.html`), and `gppt_` Bearer API key support.

## Install in Claude Code (Plugin + Skill + MCP)

Run inside Claude Code:

```bash
/plugin marketplace add Illyism/genppt-claude-plugin
/plugin install genppt@genppt
```

Or from your terminal:

```bash
claude plugin marketplace add Illyism/genppt-claude-plugin
claude plugin install genppt@genppt
```

When you first invoke a GenPPT command or tool, sign in with your GenPPT account via OAuth (or run `claude mcp login genppt`).

## Connect in Claude Desktop or Claude.ai (No CLI Needed)

1. Open **Settings -> Connectors -> Add custom connector** in Claude Desktop or on `claude.ai`.
2. Enter the remote MCP server URL:
   ```text
   https://genppt.com/mcp
   ```
3. Click **Connect**, sign in to your GenPPT account, and approve access.

## Add Directly via Claude Code CLI (MCP Only)

```bash
claude mcp add --transport http genppt https://genppt.com/mcp
```

## Included Commands & Skill

| Component | Purpose |
| --- | --- |
| `/genppt:powerpoint [topic or file]` | Read local files, repo context, or a brief and generate a designed `16:9` PowerPoint (`.pptx`) deck |
| `/genppt:carousel [platform] [topic]` | Generate a LinkedIn (`1:1` PDF), Instagram (`4:5` PNG), or TikTok (`9:16` PNG) carousel |
| `/genppt:export [deck] [format]` | Export any ready GenPPT deck to `.pptx`, `.pdf`, or slide images ZIP |
| `skills/claude-powerpoint/SKILL.md` | Automatic skill guiding Claude through visual proof, concept review, single-slide revisions, and `.pptx` export |

## Why GenPPT MCP Instead of Raw `python-pptx` or Native Text Boxes?

- **Zero local Python or XML setup:** Runs over remote Streamable HTTP (`https://genppt.com/mcp`) on macOS, Windows, Linux, and Claude web.
- **No text-box overflow:** Every slide is art-directed and rendered as a complete composition rather than unmeasured OOXML rectangles.
- **Real visual proof:** Attach live webpage screenshots (`screenshotUrl`), charts, logos (`imageUrl`), or photography (`unsplashQuery`), revise individual slides without regenerating the whole deck, and export `.pptx`, PDF, or Editable PowerPoint in Studio.

## Links

- Claude PowerPoint guide: https://genppt.com/claude-powerpoint
- Full MCP documentation & tool reference: https://genppt.com/docs/mcp
- GenPPT Studio: https://genppt.com
- Privacy Policy: https://genppt.com/blog/privacy-policy
- Terms of Service: https://genppt.com/blog/terms-of-service
