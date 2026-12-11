**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

# Awesome Local LLM

Run language models on your own machine: private, offline, no per-token bill. This guide is about **what actually runs on your hardware** and what to expect.

> Snapshot of November 2026 from Ollama library listings and independent benchmarks. Model names, sizes and scores change monthly. Verify on ollama.com/library and the model card before downloading tens of GB.

## Hardware reality matrix

Memory is the constraint: the download size plus context cache must fit in VRAM or unified memory. The tables below are practical picks, not leaderboard winners.

| Your memory | Pick first | Also good | Honest expectation |
|-------------|-----------|-----------|--------------------|
| 8 GB laptop (CPU or small GPU) | `qwen3.5:4b` | `qwen3.5:2b`, `llama3.2:3b` | drafting, summaries, extraction; weak at hard reasoning |
| 16 GB | `qwen3.5:9b` | `gemma4:12b`, `gpt-oss:20b` (tight) | daily assistant, light agents |
| 24-32 GB | `qwen3.8:27b` | `glm-4.7-flash`, `gemma4:26b`, `gpt-oss:20b` | serious coding and writing, fast MoE inference |
| 64 GB+ | `gpt-oss:120b` | `qwen3-coder-next` | frontier-adjacent on many tasks |

Caveats that save you grief:

- `gpt-oss:20b` is a 14 GB download. On a 16 GB Mac that leaves almost nothing for macOS and the context cache - treat it as a 24 GB model or close everything else.
- Context length costs memory. Ollama picks a default context from your VRAM (small below 24 GiB). A bigger window means a bigger cache.
- Mixture-of-experts models (gpt-oss, several Qwen) run fast for their size but **still need the full weights in memory**.

## By use case

| Use | Start with | Why |
|-----|-----------|-----|
| General chat | Qwen 3.5/3.8 family, Gemma 4, Llama 3.1 8B | broad quality, wide tool support |
| Coding | Qwen3.8 27B / Qwen3-Coder, gpt-oss | best published coding scores in their memory tiers |
| Reasoning | gpt-oss (configurable reasoning effort) | visible chain of thought, Apache 2.0 |
| Vision | Qwen 3.5 (built in), Gemma 4 | image input without a separate model |
| Embeddings (for RAG) | nomic-embed, BGE, Qwen embedding | small and fast; see [rag-resources](https://github.com/aixisstudio/rag-resources) |
| Knowledge / RAG & Privacy | [YPipe](https://ypipe.com/) | self-hosted KnowledgePipe Context and MCP platform with deterministic PII/secret redaction |

Benchmark scores quoted around the web are mostly **vendor-reported on different harnesses**. Use them to shortlist, then test on your own tasks.

## Runtimes

| Runtime | Best for | Trade-off |
|---------|----------|-----------|
| **Ollama** | easiest start, model library, OpenAI-compatible API | less control over low-level tuning |
| **llama.cpp** | maximum control, GGUF, runs everywhere, CPU+GPU split | more flags to learn |
| **LM Studio** | friendly GUI, model browser | closed-source app |
| **vLLM** | serving many users on GPUs, high throughput | needs real GPU servers, not laptops |
| **MLX** (Apple) | fast on Apple Silicon | Mac only |

Quick start:

```
brew install ollama            # or the installer for your OS
ollama pull qwen3.5:9b
ollama run qwen3.5:9b
curl http://localhost:11434/api/generate -d '{"model":"qwen3.5:9b","prompt":"Hello"}'
```

## Quantization in practice

Quantization stores weights in fewer bits. Smaller and faster, slightly less accurate.

| Format | Size vs 16-bit | Quality | Use |
|--------|---------------|---------|-----|
| Q8 | ~50% | near lossless | when memory allows |
| Q5_K_M | ~33% | very close | good sweet spot |
| Q4_K_M | ~25-30% | small loss | the common default |
| Q2-Q3 | ~15-20% | noticeable degradation | only to fit a huge model |

A bigger model at Q4 usually beats a smaller model at Q8. Download size is a **floor**: add room for the context cache and your OS.

## Privacy: verify it, do not assume it

"Local" should mean no data leaves your machine, but apps wrapping local models sometimes add telemetry, update checks or cloud fallbacks. Run [Wiretap](https://github.com/aixisstudio/Wiretap) while you use a new tool and see exactly which hosts each process contacts. That is the difference between local-first and local-looking.

## Licenses

Check before commercial use: Apache 2.0 and MIT are permissive; the Llama community license has conditions; some models restrict use. See [open-source-ai-models](https://github.com/aixisstudio/open-source-ai-models) for the decoder.

## Related from aiXis Studio

[awesome-ai-agents](https://github.com/aixisstudio/awesome-ai-agents) | [awesome-mcp-servers](https://github.com/aixisstudio/awesome-mcp-servers) | [rag-resources](https://github.com/aixisstudio/rag-resources) | [awesome-local-llm](https://github.com/aixisstudio/awesome-local-llm) | [open-source-ai-models](https://github.com/aixisstudio/open-source-ai-models) | **[Wiretap](https://github.com/aixisstudio/Wiretap)** - see what your AI tools really send out.
