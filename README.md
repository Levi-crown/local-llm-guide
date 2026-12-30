# Awesome Local LLM

Top open-weight AI models you can run on your own hardware, grouped by what each one is **best for**: coding, chat, agents, vision, OCR, RAG, speech and more.

**Last checked: 2026-12-30.** Download sizes come from the Ollama library, licenses from the official Hugging Face pages. "Best for" labels are editorial picks based on model cards, published benchmarks and size, not on our own tests.

## Contents

- [Quick picks](#quick-picks)
- [Pick by GPU memory](#pick-by-gpu-memory)
- [Coding](#best-for-coding)
- [Chat and general use](#best-for-chat-and-general-use)
- [Agents and tool use](#best-for-agents-and-tool-use)
- [Reasoning and math](#best-for-reasoning-and-math)
- [Vision](#best-for-vision)
- [OCR and documents](#best-for-ocr-and-documents)
- [Small devices](#best-for-small-devices)
- [Translation](#best-for-translation)
- [RAG and embeddings](#best-for-rag-and-embeddings)
- [Speech](#best-for-speech)
- [Medical research](#best-for-medical-research)
- [Fully open research models](#best-for-open-research)
- [Server-class models](#server-class-models)
- [Benchmarks](#benchmarks)
- [Tools to run them](#tools-to-run-them)
- [Quick start](#quick-start)

## Quick picks

| Best for | Pick | Download | Run |
| --- | --- | --- | --- |
| Coding, 24 GB GPU | Muse Glimmer 1.5 30B | 19 GB | `ollama run muse-glimmer-1.5` |
| Coding, 8 GB GPU | MiMo-V2.6 9B (Q4_K_M) | 6.6 GB | `ollama run mimo-v2.6:9b-q4_K_M` |
| All-round use | Qwen3.8 27B | 19 GB | `ollama run qwen3.8` |
| Everyday chat, mid-range GPU | Gemma 4 12B | 8.0 GB | `ollama run gemma4:12b` |
| Long context | Qwen4 35B-A3B | 37 GB | `ollama run qwen4` |
| Phones and old laptops | LFM3 1.7B | 1.7 GB | `ollama run lfm3` |
| OCR | GLM-OCR | 2.7 GB | `ollama run glm-ocr` |
| RAG embeddings | Qwen3-Embedding 0.6B | 639 MB | `ollama pull qwen3-embedding:0.6b` |

## Pick by GPU memory

The download must fit in memory with room left for context. If it does not fit, the model still runs partly on the CPU, but slower. On Apple Silicon, count unified memory and leave some for macOS.

| Memory | Coding | General |
| --- | --- | --- |
| 4 GB or CPU only | Not recommended | `lfm3` (1.7 GB), `granite4.1:3b` (2.1 GB) |
| 8 GB | `mimo-v2.6:9b-q4_K_M` (6.6 GB), `ornith-1.5:9b` (6.6 GB) | `qwen3.5:4b` (4.0 GB), `lfm2.5:8b` (5.2 GB) |
| 12 GB | `mimo-v2.6` (8.7 GB) | `gemma4:12b` (8.0 GB), `ministral-3:14b` (9.1 GB) |
| 16 GB | `devstral-small-2` (15 GB, tight) | `gpt-oss:20b` (14 GB, tight), `gemma4:12b` (8.0 GB) |
| 24 GB | `muse-glimmer-1.5` (19 GB), `qwen3.8` (19 GB) | `qwen3.8` (19 GB), `gemma4:26b` (19 GB) |
| 32 GB | `flint-1.1` (24 GB), `inkling-2-mini` (20 GB) | `nemotron-3.5-lightning` (25 GB) |
| 48 GB | `qwen4` (37 GB) | `qwen4` (37 GB) |
| 64 GB | `ripple-preview` (46 GB), `qwen3-coder-next` (52 GB) | `mistral-5-nano` (54 GB) |
| 96 GB or more | `ornith-1.5:122b` (77 GB) | `gpt-oss:120b` (65 GB) |

## Best for coding

| Model | Maker | Download | License | Best for |
| --- | --- | --- | --- | --- |
| [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | Meta | [19 GB](https://ollama.com/library/muse-glimmer-1.5) | Apache 2.0 | Agentic coding on one 24 GB GPU |
| [Qwen3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Alibaba | [19 GB](https://ollama.com/library/qwen3.8) | Apache 2.0 | Repository work, web UI from screenshots |
| [Inkling 2 Mini 26B](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | Thinking Machines | [20 GB](https://ollama.com/library/inkling-2-mini) | Apache 2.0 | Bug fixing and research with tools |
| [Flint 1.1 40B](https://huggingface.co/RecursiveSI/flint-v1.1) | Recursive | [24 GB](https://ollama.com/library/flint-1.1) | Apache 2.0 | Coding inside Claude Code, Codex or Cline |
| [Qwen4 35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Alibaba | [37 GB](https://ollama.com/library/qwen4) | Apache 2.0 | Large codebases, 1M context |
| [Ripple 65B Preview](https://ollama.com/library/ripple-preview) | Ricursive | [46 GB](https://ollama.com/library/ripple-preview) | Apache 2.0 | Terminal-based coding agents |
| [Qwen3-Coder-Next 80B](https://huggingface.co/Qwen/Qwen3-Coder-Next) | Alibaba | [52 GB](https://ollama.com/library/qwen3-coder-next) | Apache 2.0 | Coding on 64 GB machines |
| [Qwen3-Coder 30B](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct) | Alibaba | [19 GB](https://ollama.com/library/qwen3-coder) | Apache 2.0 | Fast code generation without a thinking phase |
| [Devstral Small 2 24B](https://huggingface.co/mistralai/Devstral-Small-2-24B-Instruct-2512) | Mistral | [15 GB](https://ollama.com/library/devstral-small-2) | Apache 2.0 | Multi-file edits on 16 to 24 GB |
| [Ornith 1.5](https://huggingface.co/ornith-ai/Ornith-1.5-9B) (9B to 397B) | Ornith AI | [from 6.6 GB](https://ollama.com/library/ornith-1.5) | MIT | One coding family across many sizes |
| [MiMo-V2.6 9B](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Distill-Qwen-9B) | Xiaomi | [8.7 GB](https://ollama.com/library/mimo-v2.6) | MIT | Coding on small GPUs |

## Best for chat and general use

| Model | Maker | Download | License | Best for |
| --- | --- | --- | --- | --- |
| [Qwen3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Alibaba | [19 GB](https://ollama.com/library/qwen3.8) | Apache 2.0 | One model for everything |
| [Gemma 4](https://huggingface.co/google/gemma-4-12B-it) (E2B to 31B) | Google | [from 7.5 GB](https://ollama.com/library/gemma4) | Apache 2.0 | Everyday chat and writing with image input |
| [gpt-oss 20B](https://huggingface.co/openai/gpt-oss-20b) and [120B](https://huggingface.co/openai/gpt-oss-120b) | OpenAI | [14 GB / 65 GB](https://ollama.com/library/gpt-oss) | Apache 2.0 | Chat with adjustable reasoning effort |
| [Qwen3.5](https://huggingface.co/Qwen/Qwen3.5-9B) (0.8B to 122B) | Alibaba | [from 1.3 GB](https://ollama.com/library/qwen3.5) | Apache 2.0 | Finding a size that fits any machine |
| [Ministral 3](https://huggingface.co/mistralai/Ministral-3-14B-Instruct-2512) (3B, 8B, 14B) | Mistral | [from 3.0 GB](https://ollama.com/library/ministral-3) | Apache 2.0 | Light assistant with 256K context |
| [Llama 3.1 8B](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | Meta | [4.9 GB](https://ollama.com/library/llama3.1) | Llama 3.1 | Older, but widely supported for fine-tuning |

## Best for agents and tool use

| Model | Maker | Download | License | Best for |
| --- | --- | --- | --- | --- |
| [Nemotron 3.5 Lightning 30B](https://ollama.com/library/nemotron-3.5-lightning) | NVIDIA | [25 GB](https://ollama.com/library/nemotron-3.5-lightning) | See model page | Always-on personal agents |
| [Mistral 5 Nano 95B Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | Mistral | [54 GB](https://ollama.com/library/mistral-5-nano) | Mistral 5 Ecosystem | Workflow automation, security analysis |
| [Qwen4 35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Alibaba | [37 GB](https://ollama.com/library/qwen4) | Apache 2.0 | Long multi-step tasks |
| [Granite 4.1](https://ollama.com/library/granite4.1) (3B, 8B, 30B) | IBM | [from 2.1 GB](https://ollama.com/library/granite4.1) | Apache 2.0 | Business tools and structured output |
| [LFM2.5 24B-A2B](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B) | Liquid AI | [15 GB](https://ollama.com/library/lfm2.5) | LFM 1.0 | Fast agents, only 2B active parameters |

## Best for reasoning and math

| Model | Maker | Download | License | Best for |
| --- | --- | --- | --- | --- |
| [Inkling 2 Mini 26B](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | Thinking Machines | [20 GB](https://ollama.com/library/inkling-2-mini) | Apache 2.0 | Hard science and math on 24 to 32 GB |
| [gpt-oss 20B](https://huggingface.co/openai/gpt-oss-20b) | OpenAI | [14 GB](https://ollama.com/library/gpt-oss) | Apache 2.0 | Reasoning on 16 GB |
| [DeepSeek-R1 distills](https://huggingface.co/deepseek-ai/DeepSeek-R1) (1.5B to 70B) | DeepSeek | [from 1.1 GB](https://ollama.com/library/deepseek-r1) | MIT | Studying visible step-by-step reasoning; older |
| [Phi-4 14B](https://huggingface.co/microsoft/phi-4) | Microsoft | [9.1 GB](https://ollama.com/library/phi4) | MIT | Math and logic on 12 GB; older, 16K context |

## Best for vision

| Model | Maker | Download | License | Best for |
| --- | --- | --- | --- | --- |
| [Qwen3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Alibaba | [19 GB](https://ollama.com/library/qwen3.8) | Apache 2.0 | Images, video and computer use |
| [Qwen3-VL](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct) (2B to 235B) | Alibaba | [from 1.9 GB](https://ollama.com/library/qwen3-vl) | Apache 2.0 | Image understanding at many sizes |
| [Molmo 3](https://huggingface.co/allenai/Molmo3-8B) (4B, 8B) | Ai2 | [from 4.5 GB](https://ollama.com/library/molmo3) | Apache 2.0 | Multi-image, 3D and spatial tasks |
| [MolmoWeb 2](https://ollama.com/library/molmoweb2) (2B to 27B) | Ai2 | [see tags](https://ollama.com/library/molmoweb2/tags) | Apache 2.0 | Browser agents that read screenshots |
| [MiniCPM-o 5.5](https://huggingface.co/openbmb/MiniCPM-o-5_5) | OpenBMB | [see files](https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf) | Apache 2.0 | Any-to-any multimodal use |

## Best for OCR and documents

| Model | Maker | Download | License | Best for |
| --- | --- | --- | --- | --- |
| [GLM-OCR](https://huggingface.co/zai-org/GLM-OCR) | Z.ai | [2.7 GB](https://ollama.com/library/glm-ocr) | MIT | OCR on a small GPU |
| [DeepSeek-OCR](https://huggingface.co/deepseek-ai/DeepSeek-OCR) | DeepSeek | [6.7 GB](https://ollama.com/library/deepseek-ocr) | MIT | Turning pages into Markdown |
| [Unlimited-OCR](https://huggingface.co/baidu/Unlimited-OCR) | Baidu | [see files](https://huggingface.co/baidu/Unlimited-OCR/tree/main) | MIT | A popular recent OCR alternative |
| [Granite Docling v2 2B](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | IBM | [see files](https://huggingface.co/ibm-granite/granite-docling-v2-2b/tree/main) | Apache 2.0 | Document conversion pipelines |

## Best for small devices

| Model | Maker | Download | License | Best for |
| --- | --- | --- | --- | --- |
| [LFM3 1.7B](https://huggingface.co/LiquidAI/LFM3-1.7B) | Liquid AI | [1.7 GB](https://ollama.com/library/lfm3) | LFM 1.0 | Tool calling on phones and laptops; its maker advises against agentic coding |
| [Qwen3.5](https://huggingface.co/Qwen/Qwen3.5-4B) (0.8B, 2B, 4B) | Alibaba | [from 1.3 GB](https://ollama.com/library/qwen3.5) | Apache 2.0 | Small models that also read images |
| [Gemma 4 E2B](https://huggingface.co/google/gemma-4-E2B-it) | Google | [7.5 GB, or 4.3 GB QAT](https://ollama.com/library/gemma4) | Apache 2.0 | On-device multimodal assistant |
| [MiniCPM5 2B](https://huggingface.co/openbmb/MiniCPM5-2B) | OpenBMB | [see files](https://huggingface.co/openbmb/MiniCPM5-2B-GGUF) | Apache 2.0 | Compact text model |
| [Granite 4.0 350M](https://ollama.com/library/granite4) | IBM | [366 MB](https://ollama.com/library/granite4) | Apache 2.0 | Simple extraction and routing |
| [Llama 3.2](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) (1B, 3B) | Meta | [from 1.3 GB](https://ollama.com/library/llama3.2) | Llama 3.2 | Older, but widely supported |

## Best for translation

| Model | Maker | Download | License | Best for |
| --- | --- | --- | --- | --- |
| [TranslateGemma](https://huggingface.co/google/translategemma-12b-it) (4B, 12B, 27B) | Google | [from 3.3 GB](https://ollama.com/library/translategemma) | Gemma | Dedicated translation |
| [Hy-MT3 1.8B](https://huggingface.co/tencent/Hy-MT3-1.8B) | Tencent | [see files](https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF) | Apache 2.0 | Lightweight translation |

## Best for RAG and embeddings

These turn text into vectors for search. They do not chat.

| Model | Maker | Download | License | Best for |
| --- | --- | --- | --- | --- |
| [Qwen3-Embedding](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) (0.6B, 4B, 8B) | Alibaba | [from 639 MB](https://ollama.com/library/qwen3-embedding) | Apache 2.0 | Default choice for RAG |
| [BGE-M3](https://huggingface.co/BAAI/bge-m3) | BAAI | [1.2 GB](https://ollama.com/library/bge-m3) | MIT | Multilingual search |
| [EmbeddingGemma 2](https://huggingface.co/google/embeddinggemma-2) | Google | [see files](https://huggingface.co/google/embeddinggemma-2/tree/main) | Apache 2.0 | Recent compact embedding model |
| [Nomic Embed Text v1.5](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5) | Nomic | [274 MB](https://ollama.com/library/nomic-embed-text) | Apache 2.0 | Very small footprint |
| [Qwen3-Reranker 0.6B](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B) | Alibaba | [see files](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B/tree/main) | Apache 2.0 | Reordering search results |

## Best for speech

| Model | Maker | Task | License | Best for |
| --- | --- | --- | --- | --- |
| [Whisper large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) | OpenAI | Speech to text | MIT | Broad tool and language support |
| [Cohere Transcribe 2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | Cohere | Speech to text | Apache 2.0 | Recent Whisper alternative |
| [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | NVIDIA | Speech to text | CC BY 4.0 | Small and fast transcription |
| [Qwen3-TTS 1.7B](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) | Alibaba | Text to speech | Apache 2.0 | Custom voices |
| [VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) | OpenBMB | Text to speech | Apache 2.0 | Open voice generation |

Clone a voice only with that person's permission.

## Best for medical research

| Model | Maker | Download | License | Best for |
| --- | --- | --- | --- | --- |
| [MedGemma 2](https://huggingface.co/google/medgemma-2-E4B-it) (E4B, 26B) | Google | [7.5 GB / 19 GB](https://ollama.com/library/medgemma2) | Health AI Developer Foundations | Building and testing health applications |

Do not use a local model as a substitute for a doctor.

## Best for open research

| Model | Maker | Download | License | Best for |
| --- | --- | --- | --- | --- |
| [Olmo 3](https://huggingface.co/allenai/Olmo-3-7B-Think) (7B, 32B) | Ai2 | [from 4.5 GB](https://ollama.com/library/olmo-3) | Apache 2.0 | Studying how a model was trained |
| [SmolLM3 3B](https://huggingface.co/HuggingFaceTB/SmolLM3-3B) | Hugging Face | [see files](https://huggingface.co/HuggingFaceTB/SmolLM3-3B/tree/main) | Apache 2.0 | Learning and fine-tuning experiments |

## Server-class models

Open weights, but too large for a normal PC. Most need a multi-GPU server.

| Model | Maker | Total / active parameters | License | Best for |
| --- | --- | --- | --- | --- |
| [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | DeepSeek | 763B / 16B | MIT | Coding agents under a permissive license |
| [GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash) | Z.ai | 320B / 18B | MIT | Coding with image and video input |
| [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | Z.ai | 754B / not listed | Custom | Z.ai's flagship for coding |
| [Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) | Moonshot AI | 2.8T / 104B | Custom | Largest model here; coding, 3D, finance |
| [Inkling 2 Small](https://huggingface.co/thinkingmachines/Inkling-2-Small) | Thinking Machines | 594B / 17B | Apache 2.0 | Agentic coding and knowledge work |
| [Mistral 5 Flash Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | Mistral | 422B / 24B | Mistral 5 Ecosystem | Self-hosted company agents |
| [Hy4.1 flash](https://huggingface.co/tencent/Hy4.1-flash) | Tencent | 220B / 12B | Tencent Hy | Office work and frontend development |
| [Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon | 1.1T / not listed | Amazon Ergo | Software engineering |

## Benchmarks

Scores from Artificial Analysis evaluations, as published in the [Muse Glimmer 1.5](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) and [Mistral 5 Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) model cards. Higher is better.

| Model | Intelligence Index | Terminal-Bench 4.1 |
| --- | --- | --- |
| Mistral 5 Nano 95B (max) | 35.6 | 32.8 |
| Muse Glimmer 1.5 30B (xhigh) | 34 | 34.9 |
| Qwen4 35B-A3B (xhigh) | 24.7 | 21.2 |
| Qwen3.8 27B (xhigh) | 20 | 5.6 |
| Inkling 2 Mini 26B (xhigh) | 20 | 5.6 |

Read these with care:

- Both tables were chosen by the makers of the top two models.
- Rankings change with the test. Thinking Machines reports Inkling 2 Mini ahead of Qwen3.8 27B on SWE-bench Pro v2 Hard, 77.9% to 73.8%.
- Scores are normally for full-precision weights. A 4-bit download can score lower.
- Try two or three models on your own work before you settle on one.

## Tools to run them

| Tool | Best for |
| --- | --- |
| [Ollama](https://github.com/ollama/ollama) | Easiest start from the command line |
| [LM Studio](https://lmstudio.ai) | Desktop app, no terminal needed |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Full control, CPU and mixed CPU/GPU use |
| [MLX LM](https://github.com/ml-explore/mlx-lm) | Apple Silicon |
| [vLLM](https://github.com/vllm-project/vllm) | Serving many users |
| [SGLang](https://github.com/sgl-project/sglang) | High-throughput serving |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp) | Stories and roleplay, single-file app |
| [LocalAI](https://github.com/mudler/LocalAI) | OpenAI-compatible self-hosted API |
| [Open WebUI](https://github.com/open-webui/open-webui) | Chat interface in the browser |
| [Jan](https://github.com/janhq/jan) | Open-source desktop chat app |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | Chat with your documents |
| [Aider](https://github.com/Aider-AI/aider) | Pair programming in the terminal |
| [Cline](https://github.com/cline/cline) | Coding agent in VS Code |
| [Continue](https://github.com/continuedev/continue) | Coding assistant in your editor |

## Quick start

1. Install [Ollama](https://ollama.com/download).
2. Choose a model that fits your memory from [the table above](#pick-by-gpu-memory).
3. Run it:

```shell
ollama run gemma4:12b
```

The first run downloads the model. After that it works offline.

## Before commercial use

Open weights does not always mean open source. Apache 2.0 and MIT are permissive. The Llama, Gemma, LFM, Mistral 5 Ecosystem, Tencent Hy, Amazon Ergo and Health AI licenses, and the custom GLM-5.4 and Kimi licenses, add their own terms. Read the license on the model page first.

## Contributing

Open an issue or pull request with the official model link, license, download size and what the model is best for.
