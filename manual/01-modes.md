# Modes: one job, one set of tools

Don't run everything together. One mode = one job = one assistant + only that job's tools + its model.

## Why

- **Fewer tools, better tool calls.** A local model picks the right tool far more often from 8 tools than from 40.
- **A smaller context.** Every tool's description is sent with every message. Fewer tools leave more room for your mail or notes, and the model answers faster.
- **Less to go wrong.** A notes chat cannot touch mail. A chat with no write tool cannot write.

Rule of thumb: keep a mode under about 15 tools.

## Why Jan needs a switcher

Jan has one on/off list of tools for all chats. There are no tools per chat or per assistant. So a mode is something outside Jan that, before Jan opens, sets:

1. which tool servers are on (all others off),
2. which assistant new chats use (its instructions and sampling),
3. which model new chats start on.

## How a switcher works

1. Quit Jan, and wait until it has really quit. Jan rewrites its own files when it quits, so an edit made while it runs is lost.
2. Back up each file it will change.
3. In Jan's data folder (`~/Library/Application Support/Jan/data`): set `active` on each server in `mcp_config.json`, and set the selected model in `settings.json`.
4. Write each file atomically: a temp file, then rename.
5. Reopen Jan.
6. Read the files back and check they kept the change.

The menu can be an Apple Shortcut with Choose from Menu, pinned to the menu bar. [prompts/05-modes.md](../prompts/05-modes.md) has your agent build it.

## Starting modes

| Mode | Tools | Model |
|---|---|---|
| Chat | none | the local model |
| Mail | mail reading; drafting only if you want it there | the local model |
| Notes | your notes tool | the local model |

Add a mode when a job keeps coming back. Never add an "Everything" mode with every tool on: that is exactly what modes avoid.

## Good to know

- A mode sets the model for **new** chats. An old chat keeps the model it started on.
- A server you switch on by hand stays on until a mode or you switch it off. The switcher only touches servers it knows.
- After a long batch of work, start a new chat. A very long chat gets slow (see [tool calls](03-tool-calls.md)).
