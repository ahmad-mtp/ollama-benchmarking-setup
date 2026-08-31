# ollama-benchmarking-setup

A suite to benchmark the actual functional performance of Ollama models in 2026, using
[OpenCode](https://opencode.ai) as the agent harness.

The question this repo exists to answer: **can a local model on consumer hardware do real
engineering work?** Not "does it write plausible code in a chat box" — can it drive an agent
loop, call tools correctly, read a repo, and land a working edit.

## Status

The harness is up and verified end-to-end. A local `gemma4:12b` derivative running under
OpenCode completes a full agentic loop against this repo:

```
✱ Glob "_smoketest/buggy.py"  1 match
→ Read _smoketest/buggy.py
← Edit _smoketest/buggy.py     ← real file modification, correct fix
```

Both the read path (`Glob` → `Read` → answer) and the write path (`Glob` → `Read` → `Edit`)
work. The fix produced by the model was verified correct by running the code.

**→ [SETUP.md](SETUP.md) has the full reproducible setup.**

## Reference machine

| | |
|---|---|
| Hardware | Apple M5, 16 GB unified memory |
| OS | macOS 26.6.2 (build 25G83) |
| Ollama | 0.33.0 (Homebrew, `homebrew.mxcl.ollama` LaunchAgent) |
| OpenCode | 1.18.25 (`anomalyco/tap`) |
| Model | `gemma4:12b-oc` — `gemma4:12b` with `num_ctx 65536` |

## Repo contents

| File | Purpose |
|---|---|
| `SETUP.md` | Step-by-step setup, verification, and troubleshooting |
| `opencode.json` | The working OpenCode → Ollama provider config |
| `README.md` | This file |

## Findings that should shape the benchmark design

These came out of getting the harness working, and each one constrains how the benchmark
itself has to be built.

### 1. Model choice is gated by tool-call format, not code quality

This is the big one. A model can be an excellent coder and still be **unusable** as an agent,
because it emits tool calls as prose instead of structured calls.

Verified on this machine against `/v1/chat/completions`:

| Model | `finish_reason` | `tool_calls` | Usable |
|---|---|---|---|
| `gemma4:12b-oc` | `tool_calls` | proper structured call | ✅ |
| `qwen2.5-coder:14b-oc` | `stop` | `null`, JSON stuffed in `content` | ❌ |

Ollama itself refuses to pair `qwen2.5-coder` with OpenCode. **The benchmark needs this as a
pre-flight gate** — screen models on tool-call conformance before spending time measuring
their engineering ability. The exact test command is in [SETUP.md](SETUP.md#5-pre-flight-gate-tool-call-conformance).

### 2. The real memory ceiling is ~12 GB, not 16

macOS wires GPU memory at roughly 75% of unified RAM. Exceeding it doesn't fail cleanly — it
spills to CPU and the model becomes unusably slow.

- `qwen3-coder:30b` (18 GB) → 39%/61% GPU/CPU split → 7-minute timeout, abandoned
- `gemma4:26b` (19 GB) → ruled out on the same math, and it is the *only* other local model
  on Ollama's recommended-for-OpenCode list

So on 16 GB the practical field is 12B-class models. Sizing the benchmark's model roster
around a 16 GB machine means accepting that constraint up front.

### 3. Ollama's 4096-token default silently breaks agent harnesses

Ollama defaults **every** model to a 4096-token context regardless of what the model supports.
OpenCode needs 64k+. This doesn't announce itself as a context error — it shows up as an agent
that loses the plot mid-task. It has to be baked into a derived model (see SETUP.md step 4).

Raising `gemma4:12b` from 4096 → 65536 cost only **0.1 GB** and stayed at 100% GPU, because
flash attention plus a `q8_0` KV cache keeps the cache small on gemma4's shared-KV /
sliding-window attention.

### 4. `ollama launch opencode` is not scriptable

The auto-config path requires an interactive TTY. `--config` ignores `--model=` and errors;
without `--config` it hangs launching the TUI and has to be killed. Writing `opencode.json`
by hand is the only reproducible path — which matters directly, since benchmark runs need to
be automated.

Related: `--model=X` works, `--model X` (with a space) fails with a misleading
*"requires an interactive terminal"* error.

## Baseline timings

Reference machine, `gemma4:12b-oc` at 64k context, 100% GPU:

| Task | Wall time |
|---|---|
| Read + summarize one file | 1:37 |
| Read + edit one file | 2:21 |

These are slow enough that a multi-file engineering task will run long. **Benchmark tasks
should be sized against these numbers**, and the harness should assume runs measured in tens
of minutes rather than minutes.

## Open questions

Two things are still unvalidated and both may be affecting the timings above:

- **`gemma4:12b` has thinking capability, left enabled and untuned.** It may be inflating the
  baseline timings. Worth measuring with it disabled before treating these numbers as a floor.
- **`"reasoning": false` in `opencode.json` is a guess.** It was never validated against
  OpenCode's actual handling of the flag for this provider.

## Next steps

- [ ] Measure the impact of disabling thinking on `gemma4:12b`
- [ ] Validate the `reasoning` flag's real effect
- [ ] Define the benchmark task set, sized to the timings above
- [ ] Build the tool-call pre-flight gate as an automated check
- [ ] Decide whether the roster stays 12B-class or the project moves to a larger-memory machine
