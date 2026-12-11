# Private AI kit

Private AI on your own Mac, that also works on a plane.

There is no code to install from here. This kit is a manual and a set of prompts. You paste each prompt into your own coding agent (Claude Code or Codex), and the agent does the setup on your Mac, step by step, asking you before it changes anything.

## What you end up with

- A strong AI model that runs on your Mac, with no internet once it is downloaded.
- Jan, a chat app for that model.
- Modes: one mode per job (Mail, Notes, Chat), each with only the tools that job needs.
- Optional: your mail, read and drafted by the AI. It never sends: you do.

## What you need

- A Mac with Apple silicon. 64 GB of memory runs the model below with room to spare. 32 GB runs a smaller one.
- About 40 GB of free disk.
- Claude Code or Codex, signed in. It only does the setup; your chats with the local model never go through it.

## The order

| Step | Prompt | Time |
|---|---|---|
| 1. The model, with cloud off | [prompts/01-ollama-and-model.md](prompts/01-ollama-and-model.md) | 30 min, mostly the download |
| 2. Jan, talking to that model | [prompts/02-jan-with-ollama.md](prompts/02-jan-with-ollama.md) | 15 min |
| 3. Mail (optional) | [prompts/03-apple-mail-mcp.md](prompts/03-apple-mail-mcp.md) | 15 min |
| 4. Spark (optional, if you use Spark) | [prompts/04-spark-cli.md](prompts/04-spark-cli.md) | 10 min |
| 5. Modes | [prompts/05-modes.md](prompts/05-modes.md) | 30 min |

Do step 1 and 2 at home, on good Wi-Fi. Then test on a plane, or with Wi-Fi off.

## How to use a prompt

1. Open Terminal, type `claude` (or `codex`) and press Return.
2. Open the prompt file, copy everything inside the grey box, paste it, press Return.
3. Read what the agent says it will do. Answer yes or no.
4. At the end it shows you proof that the step worked. If it can't, it says so.

## The manual

1. [Modes: one job, one set of tools](manual/01-modes.md)
2. [Temperature and thinking](manual/02-temperature-and-thinking.md)
3. [What makes a local model good with tools](manual/03-tool-calls.md)
4. [Safety](manual/04-safety.md)
5. [Integrations you might need](manual/05-integrations.md)

## Three rules that hold everywhere

- **Nothing sends.** The AI writes drafts. You send them.
- **Nothing deletes.** No tool in this kit deletes mail, notes or files, and no mode gets one that does.
- **Off stays off.** Cloud models stay off. A tool you switched off stays off until you switch it on.

Tested in December 2026 with Ollama 0.40, Jan 0.8.8 and Qwen 4.

## Licence

© 2026 Xcali. This kit is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may copy, adapt and share it, also commercially, as long as you credit Xcali (xcali.ai) and link to the licence. Full text in [LICENSE](LICENSE).
