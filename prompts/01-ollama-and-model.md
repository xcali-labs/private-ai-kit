# Step 1: the model, with cloud off

Paste everything in the box into Claude Code or Codex.

```text
Help me set up a private AI model on this Mac with Ollama. I am not technical: explain each step in one short sentence.

HOW YOU WORK
- Reading and checking are always fine. Before you install, download or change anything, show me the exact command and wait for my yes.
- Never send, delete or move my mail, messages or files.
- Never pull, run or list a model whose name contains "cloud". Never sign in to an Ollama account.
- Never make Ollama listen on anything other than 127.0.0.1 (never set OLLAMA_HOST to 0.0.0.0).
- If something fails, stop and tell me what failed. Do not try a riskier way round it.

DO
1. Check this Mac: chip, memory (sysctl hw.memsize), free disk, macOS version. Tell me in two lines.
2. If Ollama is not installed, tell me to download it from https://ollama.com/download, open it once, and say "done". Do not install it any other way.
3. Switch off Ollama's cloud models: write {"disable_ollama_cloud": true} to ~/.ollama/server.json (back up any existing file first). Then quit and reopen Ollama. Its Airplane mode switch alone is not enough.
4. Pick the model by memory:
   - 64 GB or more: qwen4:35b-a3b-nvfp4 (a 36 GB download, about 24 GB while it runs)
   - 32 GB: qwen3.8:27b-mlx (about 18 GB)
   Only Ollama's own library builds. Never a re-upload, a community copy or an "uncensored" version.
5. Show me the pull command and wait for my yes. Then pull it.
6. Show me the model's own sampling settings: ollama show <model> --parameters. I will need these in step 2.

PROVE IT WORKED
- cat ~/.ollama/server.json shows disable_ollama_cloud true.
- ollama list shows the model and no name with "cloud" in it.
- lsof -nP -iTCP:11434 -sTCP:LISTEN shows Ollama on 127.0.0.1 only.
- Ask me to switch Wi-Fi off. Then run: ollama run <model> "Say hello in five words." It must answer with Wi-Fi off. Then ask me to switch Wi-Fi back on.

REPORT
Three lines: the model, the sampling settings it showed, and whether the offline test passed.
```
