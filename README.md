# Slidenaut MCP Server

<img src="icon.png" alt="Slidenaut" width="96" align="right">

Slidenaut is a hosted (remote) MCP server that lets the AI agent you already use (Claude Code, Codex, Cursor, Gemini CLI, Claude, or any client that speaks MCP over HTTP) make TikTok and Instagram photo slideshows that bring users to your app, post them to your own accounts now or on a schedule, and read each post's views back so the next hooks come from what worked.

Your agent writes the words and picks or makes the pictures on your own AI account. Slidenaut stores your apps and references, plans slideshows on the formats of slideshows that reached millions of views, draws the slides as JPEGs, posts them, and reads the numbers. Slidenaut never receives your AI logins or tokens. Research tools read public TikTok post numbers through a data provider and return links and numbers only.

- Website: https://slidenaut.com (English) · https://slidenaut.com/ja/ (日本語)
- Endpoint: `https://slidenaut.com/mcp` (Streamable HTTP)
- Workflow for agents: https://slidenaut.com/skill.md
- Free, no sign-up: make a TikTok slideshow or Instagram carousel in the browser at https://slidenaut.com/carousel-maker?utm_source=github
- Official MCP Registry: `com.slidenaut/slidenaut`
- Called HookSlides until 2026-11-30: connections to hookslides.app keep working.
- Made by Fluxenic Inc. (株式会社Fluxenic), Tokyo, Japan

This repository holds the server's public metadata (`server.json`) and this documentation. The server itself is hosted at slidenaut.com; there is nothing to install or run.

## Connect

Add the server URL `https://slidenaut.com/mcp` to your client. The first time, a Slidenaut sign-in page opens in your browser (OAuth 2.1): continue with Google or Apple, enter your email and use the one-time link or 6-digit code we send, or paste your API key (`hs_…`). Use your subscription's email. No subscription yet? Start the 7-day trial at https://slidenaut.com/signup?utm_source=github, or sign in here and your agent tells you where to start it.

**Claude** (claude.ai and Claude Desktop): Settings → Connectors → Add custom connector → `https://slidenaut.com/mcp` → Connect.

**ChatGPT** (on the web): open `chatgpt.com/plugins` → plus button → Add custom MCP server → Server URL `https://slidenaut.com/mcp`, OAuth → Create as a plugin → install it and sign in ([OpenAI's guide](https://developers.openai.com/api/docs/guides/custom-mcp-server); your workspace must allow custom servers). Using an OpenAI dot? [Setup, rules and a job to paste](https://slidenaut.com/openai-dots-tiktok-slideshows?utm_source=github).

**Claude Code**

```bash
claude mcp add --transport http slidenaut https://slidenaut.com/mcp
```

Then run `/mcp` in Claude Code and choose slidenaut to sign in.

Or as a plugin:

```text
/plugin marketplace add tomoyaf/slidenaut-mcp
/plugin install slidenaut@slidenaut
```

**Codex**

```bash
codex mcp add slidenaut --url https://slidenaut.com/mcp
codex mcp login slidenaut
```

**Cursor** (`.cursor/mcp.json`)

```json
{ "mcpServers": { "slidenaut": { "url": "https://slidenaut.com/mcp" } } }
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/tomoyaf/slidenaut-mcp
```

Then run `/mcp auth slidenaut` in Gemini CLI to sign in.

**With a licence key instead of signing in** (Gemini CLI, scripts, or any client): send the header `Authorization: Bearer hs_YOUR_KEY`, or use the URL `https://slidenaut.com/mcp/k/hs_YOUR_KEY` in a client that can't send headers.

```json
{ "mcpServers": { "slidenaut": { "httpUrl": "https://slidenaut.com/mcp", "headers": { "Authorization": "Bearer hs_YOUR_KEY" } } } }
```

Then ask your agent: *"Read https://slidenaut.com/skill.md and make slideshows for my app."*

## What your agent can do (26 tools)

| Group | Tools |
|---|---|
| Start | `get_started` (workflow, rules, templates, recipes, filters, AI image prompt kit, your usage) |
| Your apps and references | `save_app`, `save_reference`, `list_library`, `get_item`, `delete_item` |
| Research | `find_viral_slideshows` (the slideshows going viral in your niche, most played first), `account_slideshows`, `study_post` (why one worked: its numbers and top comments) |
| Plan | `hook_library`, `plan_slideshows` (eight recipes: tips, transform, chat, story, sheet-ja, bubble, timeline, tiers) |
| Pictures | `upload_image` (your screenshots and photos, or images your agent generates, labelled AI-generated) |
| Slides | `create_slideshow`, `update_slideshow`, `render_slideshow` (1080x1920 for TikTok, 1080x1350 for Instagram), `export_slideshow` (phone page and zip) |
| Posting | `connect_account`, `list_accounts`, `disconnect_account`, `post_slideshow` (now or scheduled), `post_status`, `post_stats`, `list_posts`, `list_music` |
| Notes | `save_note`, `list_notes` (decisions and experiments, so a new chat picks up the work) |

- **Templates** follow what hit slideshows actually look like: TikTok's own text styles (classic outlined text, lowercase tips, white label boxes), real app screenshots or a phone in a hand, an iOS lock screen and iMessage/LINE chats drawn in code, list sheets, TierMaker boards and quiz bubbles. Text stays inside the safe zones. 25 languages, including Japanese, Arabic and Hindi.
- **Posting**: TikTok photo carousels (direct post or a draft in your TikTok inbox) and Instagram carousels (Business or Creator account). You connect each account once through TikTok's or Instagram's own login screen; you need no developer app and no API keys. TikTok's privacy level, comments and content disclosure are always asked, never preset, and nothing is posted until you agree.
- **Stats**: views, likes, comments, shares and saves per post, best first, with each post's hook.

## Try asking

- "Read https://slidenaut.com/skill.md, look at my repo, and plan 3 TikTok slideshows for my app."
- "Render the tips slideshow and show me the phone page."
- "Connect my TikTok account, then schedule the first slideshow for tomorrow at 6 pm."
- "Which of last month's posts did best, and what should the next hooks be?"

## Price

7-day free trial with a card (nothing is charged if you cancel before it ends). Then a monthly or yearly subscription at a founding price that stays yours while the subscription runs: the current step and how many seats are left at it are on https://slidenaut.com/#pricing. Two connected social accounts are included. Cancel any time at https://slidenaut.com/account.

## Support and policies

- Support: support@slidenaut.com
- Privacy: https://slidenaut.com/privacy
- Terms: https://slidenaut.com/terms
- Legal notice: https://slidenaut.com/legal-notice

## License

The documentation and metadata in this repository are MIT licensed. The Slidenaut service is operated by Fluxenic Inc. under its terms of service.
