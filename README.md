# HookSlides MCP Server

<img src="icon.png" alt="HookSlides" width="96" align="right">

HookSlides is a hosted (remote) MCP server that lets the AI agent you already use (Claude Code, Codex, Cursor, Gemini CLI, Claude, or any client that speaks MCP over HTTP) make TikTok and Instagram photo slideshows that bring users to your app, post them to your own accounts now or on a schedule, and read each post's views back so the next hooks come from what worked.

Your agent writes the words and picks or makes the pictures on your own AI account. HookSlides stores your apps and references, plans slideshows on the formats of slideshows that reached millions of views, draws the slides as JPEGs, posts them, and reads the numbers. HookSlides never receives your AI logins or tokens, and never scrapes TikTok, Instagram or Pinterest.

- Website: https://hookslides.app (English) · https://hookslides.app/ja/ (日本語)
- Endpoint: `https://hookslides.app/mcp` (Streamable HTTP)
- Workflow for agents: https://hookslides.app/skill.md
- Official MCP Registry: `app.hookslides/hookslides`
- Made by Fluxenic Inc. (株式会社Fluxenic), Tokyo, Japan

This repository holds the server's public metadata (`server.json`) and this documentation. The server itself is hosted at hookslides.app; there is nothing to install or run.

## Connect

You need a HookSlides licence key (`hs_…`). Start the 7-day free trial at https://hookslides.app; the key shows right after Stripe Checkout and is emailed to you.

**Claude Code**

```bash
claude mcp add --transport http hookslides https://hookslides.app/mcp --header "Authorization: Bearer hs_YOUR_KEY"
```

**Codex** (`~/.codex/config.toml`, with `HOOKSLIDES_KEY` set in your shell)

```toml
[mcp_servers.hookslides]
url = "https://hookslides.app/mcp"
bearer_token_env_var = "HOOKSLIDES_KEY"
```

**Cursor** (`.cursor/mcp.json`)

```json
{ "mcpServers": { "hookslides": { "url": "https://hookslides.app/mcp", "headers": { "Authorization": "Bearer hs_YOUR_KEY" } } } }
```

**Gemini CLI** (`~/.gemini/settings.json`)

```json
{ "mcpServers": { "hookslides": { "httpUrl": "https://hookslides.app/mcp", "headers": { "Authorization": "Bearer hs_YOUR_KEY" } } } }
```

**A client that can't send a header**: use the URL `https://hookslides.app/mcp/k/hs_YOUR_KEY`.

Then ask your agent: *"Read https://hookslides.app/skill.md and make slideshows for my app."*

## What your agent can do (22 tools)

| Group | Tools |
|---|---|
| Start | `get_started` (workflow, rules, templates, recipes, filters, AI image prompt kit, your usage) |
| Your apps and references | `save_app`, `save_reference`, `list_library`, `get_item`, `delete_item` |
| Plan | `hook_library`, `plan_slideshows` (eight recipes: tips, transform, chat, story, sheet-ja, bubble, timeline, tiers) |
| Pictures | `upload_image` (your screenshots and photos, or images your agent generates, labelled AI-generated), `search_pexels`, `add_pexels_image` |
| Slides | `create_slideshow`, `update_slideshow`, `render_slideshow` (1080x1920 for TikTok, 1080x1350 for Instagram), `export_slideshow` (phone page and zip) |
| Posting | `connect_account`, `list_accounts`, `disconnect_account`, `post_slideshow` (now or scheduled), `post_status`, `post_stats`, `list_music` |

- **Templates** follow what hit slideshows actually look like: TikTok's own text styles (classic outlined text, lowercase tips, white label boxes), real app screenshots or a phone in a hand, an iOS lock screen and iMessage/LINE chats drawn in code, list sheets, TierMaker boards and quiz bubbles. Text stays inside the safe zones. 25 languages, including Japanese, Arabic and Hindi.
- **Posting**: TikTok photo carousels (direct post or a draft in your TikTok inbox) and Instagram carousels (Business or Creator account). You connect each account once through TikTok's or Instagram's own login screen; you need no developer app and no API keys. TikTok's privacy level, comments and content disclosure are always asked, never preset, and nothing is posted until you agree.
- **Stats**: views, likes, comments, shares and saves per post, best first, with each post's hook.

## Try asking

- "Read https://hookslides.app/skill.md, look at my repo, and plan 3 TikTok slideshows for my app."
- "Render the tips slideshow and show me the phone page."
- "Connect my TikTok account, then schedule the first slideshow for tomorrow at 6 pm."
- "Which of last month's posts did best, and what should the next hooks be?"

## Price

7-day free trial with a card (nothing is charged if you cancel before it ends). Then a monthly or yearly subscription at a founding price that stays yours while the subscription runs: the current step and how many seats are left at it are on https://hookslides.app/#pricing. Two connected social accounts are included. Cancel any time at https://hookslides.app/account.

## Support and policies

- Support: support@hookslides.app
- Privacy: https://hookslides.app/privacy
- Terms: https://hookslides.app/terms
- Legal notice: https://hookslides.app/legal-notice

## License

The documentation and metadata in this repository are MIT licensed. The HookSlides service is operated by Fluxenic Inc. under its terms of service.
