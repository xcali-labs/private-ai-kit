# Step 2: Jan, talking to that model

Do step 1 first. Paste everything in the box into Claude Code or Codex.

```text
Help me set up Jan (https://jan.ai), a free chat app, so it talks to the Ollama model on this Mac. I am not technical: explain each step in one short sentence.

HOW YOU WORK
- Reading and checking are always fine. Before you install or change anything, show me what you will do and wait for my yes.
- Jan rewrites its own files when it quits. So never edit Jan's files while it runs: quit it first (pgrep -x Jan-Desktop must show nothing), back up the file, edit, then reopen Jan. Prefer guiding me through Jan's own Settings screens.
- Never add a model whose name contains "cloud". Never press, or tell me to press, "Refresh models" on the Ollama provider: it can pull in Ollama's cloud models.
- Never send, delete or move my mail, messages or files.

DO
1. If Jan is not installed, tell me to download it from https://jan.ai and open it once.
2. Guide me in Jan: Settings, Model Providers, add an OpenAI-compatible provider. Name: ollama. Base URL: http://127.0.0.1:11434/v1. API key: leave empty.
3. Add the model from step 1 by its exact name (run ollama list to get it). Open the model's settings (the pencil) and switch on Tools. Leave Vision off unless we have tested it.
4. Make one assistant called "Chat". Set its sampling to the model's own values from: ollama show <model> --parameters. For Qwen 4 that is temperature 1, top_p 0.95, top_k 20. Leave everything else as it is.
5. Read the context length the model runs with: start a chat, then run ollama ps and read the CONTEXT column. Under 32,000 is too small for long documents; tell me if so.

PROVE IT WORKED
- In Jan: a new chat, the Chat assistant, the Ollama model. Ask "What is 17 times 23?" and get 391.
- Ask me to switch Wi-Fi off and ask Jan one more question. It must answer. Then Wi-Fi back on.
- ollama list still shows no name with "cloud" in it.

REPORT
Three lines: Jan's version, the model Jan uses, and whether the offline test passed.
```

Good to know: the first answer after a restart takes a few seconds while the model loads. Qwen 4 thinks before it answers, and Jan has no switch to turn that off for Ollama models yet. See [the manual](../manual/02-temperature-and-thinking.md).
