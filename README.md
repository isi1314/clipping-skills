# Clipping Skills for AI Agents

Agent skills that turn Claude, Cursor, Codex or any agent into a short-form clip editor, powered by the [ClipAI MCP](https://clipai.online/mcp).

Paste a viral Short and your agent explains why it worked, then finds your own version inside your long video. Before you post, it checks your clip's hook. After an upload, it roasts the whole batch and tells you which clips to post first.

Each skill is a short editing workflow: what a good clip editor checks, the traps to avoid, and the report to produce. Every score comes from a tool response.

## Install

```bash
npx skills add isi1314/clipping-skills
```

Claude Code can also install it as a plugin, which registers the MCP at the same time:

```bash
claude plugin marketplace add isi1314/clipping-skills
claude plugin install clipping@clipai
```

## Setup

Make an API key in ClipAI under **Settings > API keys** (it starts with `clip_`), then:

- Claude Code: `claude mcp add clipai --env CLIPAI_API_KEY=clip_... -- npx -y clipai-mcp`
- Other clients: run `npx -y clipai-mcp` with `CLIPAI_API_KEY` set. Details: [clipai.online/mcp](https://clipai.online/mcp).
- Any chat app that cannot install skills: paste `skills/clipai-mcp/SKILL.md`, then the skill you want.

Scoring, finding moments and rendering need a paid ClipAI plan.

Automation tools (Zapier, Make, n8n, Pipedream) and scripts can call the same routes over HTTP: see the [REST API reference](API.md).

## Skills

- **why-it-worked**: paste a viral Short or TikTok. Get its hook type, its first line, the promise it makes and the second it pays off, then your own clips with the same shape.
- **hook-check**: five pass-or-fix checks on a clip's opening before you post, each with the exact trim.
- **clip-roast**: a blunt Post / Fix / Drop ranking of one video's clips, and the one habit costing you views.
- **clipai-mcp**: how to connect, what each tool costs, how to read a score.

## License

MIT
