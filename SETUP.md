# Setup Guide: OpenCode + local Ollama

Verified end-to-end on Apple M5 / 16 GB / macOS 26.6.2 on 2026-08-31.

Every command here was run on that machine. The failure modes in
[Troubleshooting](#troubleshooting) are ones actually hit during setup, not hypotheticals.

---

## Prerequisites

- Apple Silicon Mac. **16 GB unified memory is the tested floor** — see
  [the memory ceiling](#the-memory-ceiling) before picking a model.
- Homebrew.

---

## 1. Install Ollama

```bash
brew install ollama
brew services start ollama
```

Verify:

```bash
ollama --version        # tested against 0.33.0
curl -s http://localhost:11434/api/version
```

---

## 2. Tune the Ollama daemon

Two environment variables materially change what fits in memory. Without them, a 64k context
window is far more expensive than it needs to be.

Edit the LaunchAgent plist at
`~/Library/LaunchAgents/homebrew.mxcl.ollama.plist` and add:

```xml
<key>EnvironmentVariables</key>
<dict>
    <key>OLLAMA_FLASH_ATTENTION</key>
    <string>1</string>
    <key>OLLAMA_KV_CACHE_TYPE</key>
    <string>q8_0</string>
</dict>
```

Reload:

```bash
brew services restart ollama
```

**Why this matters:** flash attention plus an 8-bit KV cache is what makes the jump from 4096
to 65536 tokens cost only ~0.1 GB on `gemma4:12b`. Skip this step and the context increase in
step 4 may push you off the GPU.

> Note: `OLLAMA_CONTEXT_LENGTH` also exists as a daemon-wide default, but a per-model
> `Modelfile` (step 4) is the reproducible choice — it travels with the model tag instead of
> depending on daemon state.

---

## 3. Install OpenCode

```bash
brew install anomalyco/tap/opencode
opencode --version      # tested against 1.18.25
```

**The tap moved.** Older guides still say `sst/tap`; that is stale. Use `anomalyco/tap`.

---

## 4. Pull a model and raise its context window

```bash
ollama pull gemma4:12b          # 7.6 GB
```

Ollama defaults **every** model to a 4096-token context regardless of what the model actually
supports. OpenCode needs 64k+. Bake the real value into a derived model so it travels with the
tag and every benchmark run gets the same thing:

```bash
printf 'FROM gemma4:12b\nPARAMETER num_ctx 65536\n' > Modelfile
ollama create gemma4:12b-oc -f Modelfile
```

Confirm the derived tag exists:

```bash
ollama list | grep gemma4
```

This step is **mandatory**, and skipping it does not produce an obvious context error — it
produces an agent that quietly loses the plot partway through a task.

---

## 5. Pre-flight gate: tool-call conformance

**Run this before adopting any model.** A model can write excellent code and still be useless
as an agent because it returns tool calls as prose rather than structured calls. This is the
single most important screen, and it takes seconds.

```bash
curl -s http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemma4:12b-oc",
    "messages": [{"role":"user","content":"Read the file src/main.py"}],
    "tools": [{
      "type": "function",
      "function": {
        "name": "read_file",
        "description": "Read a file from disk",
        "parameters": {
          "type": "object",
          "properties": {"path": {"type": "string"}},
          "required": ["path"]
        }
      }
    }]
  }' | jq '{finish_reason: .choices[0].finish_reason,
            content: .choices[0].message.content,
            tool_calls: .choices[0].message.tool_calls}'
```

### Pass — `gemma4:12b-oc`

```json
{
  "finish_reason": "tool_calls",
  "content": "",
  "tool_calls": [
    {
      "id": "call_c4q4dznf",
      "type": "function",
      "function": { "name": "read_file", "arguments": "{\"path\":\"src/main.py\"}" }
    }
  ]
}
```

### Fail — `qwen2.5-coder:14b-oc`

```json
{
  "finish_reason": "stop",
  "content": "{\n  \"name\": \"read_file\",\n  \"arguments\": {\n    \"path\": \"src/main.py\"\n  }\n}",
  "tool_calls": null
}
```

The model produced the right *intent* and the wrong *shape*. `finish_reason` is `stop`,
`tool_calls` is `null`, and the call is stranded in `content` as text. OpenCode cannot dispatch
that, and Ollama itself declines to pair `qwen2.5-coder` with OpenCode.

**The gate:** `finish_reason == "tool_calls"` and `tool_calls != null`. Anything else, reject
the model regardless of how well it writes code.

---

## 6. Connect OpenCode to Ollama

Write `opencode.json` in the repo root. This repo's copy is the working config:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": {
        "baseURL": "http://localhost:11434/v1",
        "apiKey": "ollama",
        "timeout": false,
        "headerTimeout": 600000,
        "chunkTimeout": 300000
      },
      "models": {
        "gemma4:12b-oc": {
          "name": "Gemma4 12B (64k ctx)",
          "tool_call": true,
          "reasoning": false,
          "attachment": false,
          "limit": { "context": 65536, "output": 16384 },
          "cost": { "input": 0, "output": 0 }
        }
      }
    }
  },
  "model": "ollama/gemma4:12b-oc",
  "small_model": "ollama/gemma4:12b-oc"
}
```

Notes on specific fields:

- **`apiKey: "ollama"`** — a placeholder. Ollama ignores it, but the OpenAI-compatible client
  requires *something*.
- **The timeouts are deliberately enormous.** Local generation is slow (see
  [baseline timings](README.md#baseline-timings)); default timeouts will cut runs off mid-task.
- **`reasoning: false` is an unvalidated guess.** It has not been tested against OpenCode's
  actual handling of the flag for this provider — see
  [open questions](README.md#open-questions).
- **Repo-local, not global.** The global config at `~/.config/opencode/opencode.jsonc` is left
  empty. Keeping the provider config in the repo means a benchmark run is reproducible from a
  clone.

Do **not** try to generate this with `ollama launch opencode` — see
[Troubleshooting](#ollama-launch-opencode-hangs-or-errors).

---

## 7. Verify end to end

Config visible to OpenCode:

```bash
opencode models | grep ollama
```

Then run a real agentic task — a prompt that *cannot* be answered without tool use:

```bash
opencode run --model=ollama/gemma4:12b-oc "What is this project? Read the README."
```

Expected: a tool chain, not just prose.

```
> build · gemma4:12b-oc
✱ Glob "README.md" 1 match
→ Read README.md
This project is a suite to benchmark the functional performance of ollama models in 2026...
```

**Also verify the write path.** A benchmark harness is worthless if the agent can read but not
edit. Plant a file with a known bug, ask for a fix, and check the result actually runs:

```
✱ Glob "_smoketest/buggy.py"  1 match
→ Read _smoketest/buggy.py
← Edit _smoketest/buggy.py
```

Both paths were confirmed working on the reference machine, with the model's fix verified
correct by execution.

---

## Troubleshooting

### The memory ceiling

macOS wires GPU memory at roughly **75% of unified RAM**. On a 16 GB machine that is ~12 GB,
not 16.

Exceeding it does not fail cleanly. The model loads, spills to CPU, and becomes unusably slow:

- `qwen3-coder:30b` (18 GB) → 39% GPU / 61% CPU → 7-minute timeout on a trivial task
- `gemma4:26b` (19 GB) → ruled out on the same math

Check what actually happened after loading a model:

```bash
ollama ps      # PROCESSOR column must read 100% GPU
```

Anything less than 100% GPU means you are over the ceiling. Drop to a smaller model rather
than trying to tune around it.

### `ollama launch opencode` hangs or errors

The auto-config path **requires an interactive TTY and cannot run headlessly.**

- With `--config`: forces interactive selection, ignores `--model=`, and errors.
- Without `--config`: hangs launching the TUI and has to be killed.

There is no scriptable form. Write `opencode.json` by hand (step 6) — that is the only
reproducible path, which matters because benchmark runs need automation.

If a launch attempt leaves stray processes behind:

```bash
pkill -f "opencode"
brew services restart ollama
curl -s http://localhost:11434/api/version   # confirm the daemon is healthy again
```

### `--model X` fails with "requires an interactive terminal"

Use the `=` form. `--model=ollama/gemma4:12b-oc` works; `--model ollama/gemma4:12b-oc` fails
with a misleading error about interactive terminals that has nothing to do with the real cause.

### The agent loses track mid-task

Almost certainly the 4096-token default (step 4). Confirm the context the model actually
loaded with:

```bash
ollama ps      # CONTEXT column
```

It should read 65536. If it reads 4096, you are running the base tag rather than the `-oc`
derivative.

### First request after idle is slow

The model unloads after a keep-alive window and reloads cold on the next request. Cold load on
the reference machine adds roughly 10 seconds. For benchmark runs, warm the model first so
load time does not land inside a measured task.

---

## Known-good versions

| Component | Version |
|---|---|
| macOS | 26.6.2 (25G83) |
| Ollama | 0.33.0 |
| OpenCode | 1.18.25 |
| `@opencode-ai/plugin` | 1.18.25 |
| Model | `gemma4:12b` → `gemma4:12b-oc` |
