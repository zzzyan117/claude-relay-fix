# claude-relay (vLLM-patched fork)

Proxy server that lets [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) (and any Anthropic API client) talk to self-hosted **sglang** / **vLLM** backends. Converts Anthropic API format to OpenAI-compatible format on the fly, streams responses back in Anthropic SSE format, and applies KV cache normalizations that push prefix-cache hit rates from ~22% to 95%+.

## 📌 Origin

Forked from **[voipmonitor/claude-relay](https://github.com/voipmonitor/claude-relay)** (MIT License, commit `8723080`).

## 🔧 Changes in this fork

Three patches were made to make the relay work reliably with a **Qwen3.8-27B** vLLM backend when used from Claude Code Desktop:

### 1. Zero-Width Space (ZWSP) injection — vLLM tokenizer crash workaround

**Problem:** vLLM has a tokenizer bug where certain token sequences in message content (e.g. `"benchmark.py"` followed by `"select"` in a specific context) cause the worker process to crash and reset the TCP connection (`[WinError 64] / ConnectionResetError`). This happened frequently with real Claude Code conversations, causing 502 errors.

**Fix:** When the relay detects a connection reset from the backend, it automatically injects `U+200B` (zero-width space) every 200 characters into all text content (messages + tool descriptions) and retries the request. The zero-width space is invisible to the model but breaks the offending token sequence, allowing vLLM to process the request normally.

**Files changed:** `claude_relay/server.py` — added `_inject_zwsp()` function and connection-reset retry logic.

### 2. UTF-8 encoding for debug dumps

**Problem:** Debug dump files (`debug/*_anthropic.json`, `debug/*_openai.json`) were written with the system default encoding (GBK on Windows), causing encoding errors when the request contained non-ASCII characters (e.g. Chinese text).

**Fix:** Explicitly open debug dump files with `encoding="utf-8"` and `ensure_ascii=False`.

**Files changed:** `claude_relay/server.py` — two `open()` calls patched.

### 3. Force-disable extended thinking for vLLM/Qwen backend

**Problem:** Qwen3.8's thinking mode burns output tokens (budget) without Claude Code being able to use them, causing `max_tokens` truncation and broken responses.

**Fix:** Force-disabled extended thinking in `convert_request.py` — thinking parameters are no longer forwarded to the vLLM backend. Thinking blocks from conversation history are still stripped properly.

**Files changed:** `claude_relay/convert_request.py` — simplified thinking handling to always-off.

**Bonus:** `claude_relay/backend.py` — added `enable_thinking=False` default for non-thinking requests to ensure vLLM's thinking mode is explicitly disabled.

---

## Quick start

```bash
git clone https://github.com/<your-username>/claude-relay.git
cd claude-relay
pip install -r requirements.txt

# Point at your vLLM backend
python -m claude_relay --backend http://your-vllm-host:port
```

Point Claude Code at the proxy:

```bash
export ANTHROPIC_BASE_URL=http://localhost:5021
claude
```

## Command-line options

```
Usage: python -m claude_relay [OPTIONS]

Server:
  --host HOST               Listen address (default: 0.0.0.0)
  --port PORT               Listen port (default: 5021)
  --config PATH             TOML config file
  --backend URL             sglang/vLLM backend URL (default: http://localhost:30000)
  --model-route SPEC        Per-model backend route: MODEL=URL[,UPSTREAM_MODEL]
  --ttl SECONDS             Backend auto-detection cache TTL (default: 30)
  --log-level LEVEL         Logging level (default: INFO)

Vision (image agent):
  --vision-url URL          Vision model endpoint -- enables image agent
  --vision-model NAME       Vision model name (required with --vision-url)
  --no-image-agent          Force-disable image agent even if vision URL is set

KV cache normalization (all enabled by default):
  --no-sort-tools           Don't sort tools alphabetically
  --no-strip-billing        Keep x-anthropic-billing-header in system prompt
  --no-strip-cache-control  Keep cache_control fields (unused by sglang/vLLM)
  --no-strip-date           Keep date-injection blocks in user messages

Debug:
  --dump-requests           Dump request bodies to debug/ directory
  --dump-responses          Dump Anthropic SSE response bodies to debug/ directory
  --tool-debug              Dump raw backend SSE for tool requests
  --debug-max-age HOURS     Auto-delete debug files older than this (default: 24)
```

## How it works

```
Claude Code  ──Anthropic API──►  claude-relay  ──OpenAI API──►  vLLM / sglang
             ◄──Anthropic SSE──              ◄──OpenAI SSE---
```

The relay translates:
- **Request:** Anthropic Messages API → OpenAI Chat Completions API (tools, images, thinking, etc.)
- **Response:** OpenAI SSE stream → Anthropic SSE stream (content blocks, tool use, stop reasons, etc.)

## ZWSP workaround details

vLLM (as of 2026-08) has a tokenizer bug where specific token sequences cause worker crashes. The relay handles this transparently:

1. First attempt sends the request as-is to vLLM
2. If vLLM resets the connection (`WinError 64`, `ConnectionResetError`, etc.), the relay injects `U+200B` every 200 chars into all text content
3. The modified request is retried — vLLM processes it normally
4. The response is streamed back to the client as if nothing happened

The zero-width space (`U+200B`) is a Unicode formatting character that:
- Is invisible in rendered text
- Has no semantic effect on the model's understanding
- Breaks the specific token sequences that trigger the vLLM crash

## License

MIT License — see [LICENSE](LICENSE). Original work © voipmonitor, modifications © their respective authors.
