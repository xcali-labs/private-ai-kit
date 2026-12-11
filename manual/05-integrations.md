# Integrations you might need

## Apple Mail MCP

https://github.com/xcali-labs/macos-mail-mcp (public, MIT)

Lets an AI search and read Apple Mail and save drafts. No send command. A draft can go to any address. An address you have never written to is named in a warning, so you check it before you send. Gmail works through Apple Mail. Two entries in Jan: `--read-only` and `--write-only`, so drafting can be its own switch. Setup: [prompts/03-apple-mail-mcp.md](../prompts/03-apple-mail-mcp.md).

## Spark

https://sparkmailapp.com

A mail app for Mac and iPhone with a command line tool for AI agents: Spark Desktop, Settings, AI Agents, Setup CLI. Access per account: Read on every plan, Triage (drafts, archive, move) on Pro. Never pick Send. Spark Desktop must be open. Setup: [prompts/04-spark-cli.md](../prompts/04-spark-cli.md). For the strictest privacy, use Apple Mail with the tool above.

## XCOM

One door between an AI and your messages: mail, WhatsApp, calendar. Each channel has an on/off switch only you can flip, with Touch ID or your password, and XCOM itself never sends anything. It suits a small relay you own, for example a Mac mini at home: your channels land there, XCOM checks your switches, and your AI (local or cloud) reads through it. Switch a channel off and the AI loses it at once.

- **Licence:** Apache-2.0, copyright Xcali.
- **Access:** a private repository for now. Ask Peter (Xcali) for access and help setting it up.

## The Jan launcher

A menu under Jan's icon: pick a mode and Jan reopens with that mode's model, instructions and tools. It is the mode switcher from [01-modes.md](01-modes.md) with a menu. Concept only here: [prompts/05-modes.md](../prompts/05-modes.md) has your agent build your own.

## Jan and Ollama

- Jan: https://jan.ai (free, open source)
- Ollama: https://ollama.com (free, open source)
