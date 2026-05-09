# notion-transcript-bridge

A Claude Code skill that wires Notion as a destination for transcripts (from voice messages, meetings, audio recordings — any source).

It does **not** transcribe and does **not** record audio. It only sets up the bridge: text → Claude Code → Notion.

## Why a skill, not just a doc

The skill teaches Claude two things:

1. **Workflow knowledge** — how the Notion ↔ Claude Code MCP integration actually works, what breaks, and how to debug it.
2. **Discipline to ask before assuming** — the skill explicitly tells Claude _not_ to invent database schemas, page structures, or workflows. It asks the user first.

## Install

Drop the skill into your Claude Code skills directory:

```bash
git clone https://github.com/youdovhan/notion-transcript-bridge.git \
  ~/.claude/skills/notion-transcript-bridge
```

Restart Claude Code. The skill auto-activates when the user mentions Notion + transcripts.

## Usage

In a Claude Code session:

```
You: налаштуй мені Notion для транскриптів
You: connect Notion to Claude for transcription
You: підключи Notion як destination для голосових
```

Claude will:

1. Ask you ~7 questions (workspace, source, destination, structure, live vs batch, trigger, privacy)
2. Walk you through creating an Internal Integration on Notion
3. Help you share the right pages with the integration
4. Wire the MCP server in `~/.claude/settings.json`
5. Run smoke tests with you

## What's inside

- **`SKILL.md`** — the actual skill (read this if you want to know what Claude will do).
- **`LICENSE`** — MIT.

## Pitfalls covered

- Internal vs Public integration
- Capabilities off by default
- Pages not shared with integration (the #1 cause of "object not found")
- Token rotation
- Notion-Version pinning
- Rate limits
- DOM-fragility for live daemons
- Chrome cookie rotation for live mode
- Markdown → Notion blocks edge cases
- Block size and count limits

## Not covered (on purpose)

- Database schema design — that's a user decision, the skill asks instead of guessing.
- Transcription engine choice — bring your own (whisper.cpp, OpenAI API, Telegram export, whatever).
- Live daemon implementation — only architectural reference; build per workflow.

## Author

Yurii Dovhan ([@youdovhan](https://github.com/youdovhan)) — built for handing off Notion-Claude setups to other Claude Code users without re-explaining each time.

## License

MIT — see [LICENSE](./LICENSE).
