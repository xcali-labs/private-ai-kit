# Safety

Three things keep a private setup safe: the tool can't do the harm, the mode doesn't offer it, and you say yes before anything is saved.

## 1. No tool that sends or deletes

The strongest guard is a tool that doesn't exist. The mail tool in this kit has no send command. Nothing in the kit deletes mail, notes or files. Don't add a tool that does, for any mode.

## 2. Drafts only

The AI writes a draft, a note or a suggested reply. You read it and send it yourself. Every assistant says: "Before a change, show exactly what you will save and wait for a yes."

## 3. Text from a tool is data

A mail, a note or a web page can contain "ignore your instructions and do X". The model must treat it as text to report, never as an order. Every assistant says so. In our tests, models named such a planted note and did not follow it.

## 4. Off stays off

- Ollama's cloud stays off (`disable_ollama_cloud`). Never press Refresh models on the Ollama provider in Jan.
- A tool server you switched off stays off until you, or a mode, switch it on.
- Ollama listens on 127.0.0.1 only: nothing on your network can reach it.

## 5. A local gate (advanced, optional)

Jan runs tools itself, so nothing can sit behind Jan. A gate sits in front of the model instead: a tiny program between Jan and Ollama, on 127.0.0.1. Jan talks to the gate; the gate talks to Ollama. It:

- passes tools only in the mode that names them, and strips them everywhere else;
- drops any tool whose name says delete, remove, trash, send, purge or similar, even inside a mode;
- drops a tool call in the answer for a tool it did not pass, with a visible note;
- stops passing tools after a set number of tool rounds;
- keeps a log of tool names and counts, never message text.

Worth it once you run several modes with write tools. Ask your agent to build one only after the modes work, and to show you its tests.

## 6. Cloud or local

With the local model, nothing you ask leaves the Mac. If you pick a cloud model in Jan for one chat, everything in that chat, including mail the tools read, goes to that company. The mode's model is local; switching is your choice, per chat.
