# Temperature and thinking

**Temperature** is how freely the model picks words. **Thinking** means it reasons before it answers: slower, more careful.

## The rule: use the maker's sampling

```sh
ollama show qwen4:35b-a3b-nvfp4 --parameters
```

For Qwen 4 that prints temperature 1, top_p 0.95, top_k 20. Set all three on your Jan assistant and leave the rest alone. Don't lower the temperature to make it "more careful": with Qwen that makes it loop.

## What we measured (December 2026, Qwen 4)

| Task | Temperature | Thinking | Why |
|---|---|---|---|
| Sorting and tagging that you check batch by batch | 1.0 | Off | 4 to 5 times faster, no wrong actions. Missed 3 to 6 of 38 items |
| Long jobs with tools, "pick up where we left off" | 1.0 | On | Caught 38 of 38, 2.4 times faster than at 0.3 |
| Facts, long documents, careful writing | 1.0 | On | The reasoning is where the accuracy comes from |
| Quick chat, rewording, translation | 1.0 | Off | Same answer, much faster |
| Anything at 0.2 to 0.3 with thinking on | Don't | | Qwen loops: it thought for 8,000 tokens and gave an empty reply |

## Thinking on or off

- **In Jan, thinking is on.** Jan 0.8.8 has no thinking switch for Ollama models.
- **For a quick job without it,** use Terminal: `ollama run qwen4:35b-a3b-nvfp4 --think=false`.

## Context

- At least 32,000 tokens for chat, 64,000 for long jobs with tools. Too small and the model drops text without telling you.
- `ollama ps` shows it while a chat runs (the CONTEXT column).
- **Start a new chat after a long batch.** One chat that grew to about 146,000 tokens ran at a third of its first speed.

## Which model

| Mac memory | Model | Download | In use |
|---|---|---|---|
| 64 GB or more | `qwen4:35b-a3b-nvfp4` | 36 GB | about 24 GB |
| 32 GB | `qwen3.8:27b-mlx` | 18 GB | about 18 GB |

Only Ollama's own library builds (`mlx` or `nvfp4` in the name). Never a re-upload or an "uncensored" copy. Never a name with `cloud` in it.
