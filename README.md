<p align="center"><img src="banner.svg" alt="Local LLM Guide: the right model for your GPU" width="100%"></p>

<p align="center">Open-weight AI models you can run on your own computer, with what each one is best for, the GPU it fits, and where to download it.</p>

<p align="center"><b><a href="#pick-by-gpu">Pick by GPU</a></b> · <a href="#coding">Coding</a> · <a href="#chat-and-general-use">Chat and general use</a> · <a href="#agents-and-tool-use">Agents and tool use</a> · <a href="#reasoning-and-math">Reasoning and math</a> · <a href="#vision">Vision</a> · <a href="#ocr-and-documents">OCR and documents</a> · <a href="#small-devices">Small devices</a> · <a href="#translation">Translation</a> · <a href="#rag-and-embeddings">RAG and embeddings</a> · <a href="#speech">Speech</a> · <a href="#medical-research">Medical research</a> · <a href="#open-research">Open research</a> · <a href="#server-class-models">Server-class</a> · <a href="#benchmarks">Benchmarks</a> · <a href="#tools-to-run-them">Tools</a></p>

<p align="center"><sub>Last checked: 2026-12-30</sub></p>

---

## Pick by GPU

Find your GPU memory, then copy the command.

| GPU memory | Example GPUs | Best for coding | Best for general use |
| --- | --- | --- | --- |
| **4 GB** | GTX 1650, RTX 3050 4GB | Not recommended | `ollama run lfm3` |
| **8 GB** | RTX 3060 Ti, RTX 4060 | `ollama run mimo-v2.6:9b-q4_K_M` | `ollama run lfm2.5:8b` |
| **12 GB** | RTX 3060 12GB, RTX 4070 | `ollama run mimo-v2.6` | `ollama run gemma4:12b` |
| **16 GB** | RTX 4060 Ti 16GB, RTX 4080 | `ollama run mimo-v2.6` | `ollama run gpt-oss:20b` |
| **24 GB** | RTX 3090, RTX 4090 | `ollama run muse-glimmer-1.5` | `ollama run qwen3.8` |
| **32 GB** | RTX 5090 | `ollama run flint-1.1` | `ollama run nemotron-3.5-lightning` |
| **48 GB** | 2x RTX 3090, RTX 6000 Ada | `ollama run qwen4` | `ollama run qwen4` |
| **64 GB** | 2x RTX 5090 | `ollama run qwen3-coder-next` | `ollama run mistral-5-nano` |
| **96 GB** | RTX PRO 6000 Blackwell | `ollama run ornith-1.5:122b` | `ollama run gpt-oss:120b` |

**How the GPU fit works:** it is an estimate from the download size, plus some room for context. Long contexts need more memory. A smaller GPU can still run most of these through Ollama, but part of the model moves to the CPU and it gets slower. AMD cards with the same memory also work where your tool supports them. On a Mac, use unified memory and leave some for macOS.

**About the downloads:** every link goes to the Ollama library or to the model maker's own Hugging Face page. Sizes are for the Ollama version when there is one, and for the Hugging Face files otherwise. For model families, the Hugging Face link opens one size. The maker's page lists the rest.

## Coding

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Muse Glimmer 1.5 30B**<br>Meta | Agentic coding on one GPU | 19 GB | **24 GB** (RTX 3090 / 4090) | [Ollama](https://ollama.com/library/muse-glimmer-1.5)<br>[Hugging Face](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | Apache 2.0 |
| **Qwen3.8 27B**<br>Alibaba | Repository work, web UI from screenshots | 19 GB | **24 GB** (RTX 3090 / 4090) | [Ollama](https://ollama.com/library/qwen3.8)<br>[Hugging Face](https://huggingface.co/Qwen/Qwen3.8-27B) | Apache 2.0 |
| **Inkling 2 Mini 26B**<br>Thinking Machines | Bug fixing and research with tools | 20 GB | **24 GB** (RTX 3090 / 4090) | [Ollama](https://ollama.com/library/inkling-2-mini)<br>[Hugging Face](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | Apache 2.0 |
| **Flint 1.1 40B**<br>Recursive | Coding inside Claude Code, Codex or Cline | 24 GB | **32 GB** (RTX 5090) | [Ollama](https://ollama.com/library/flint-1.1)<br>[Hugging Face](https://huggingface.co/RecursiveSI/flint-v1.1) | Apache 2.0 |
| **Qwen4 35B-A3B**<br>Alibaba | Large codebases, 1M context | 37 GB | **48 GB** (2x RTX 3090) | [Ollama](https://ollama.com/library/qwen4)<br>[Hugging Face](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Apache 2.0 |
| **Ripple 65B Preview**<br>Ricursive | Terminal-based coding agents | 46 GB | **64 GB** (2x RTX 5090) | [Ollama](https://ollama.com/library/ripple-preview)<br>[Hugging Face](https://huggingface.co/ricursiveAI/Ripple-65B-Preview) | Apache 2.0 |
| **Qwen3-Coder-Next 80B**<br>Alibaba | Coding on 64 GB machines | 52 GB | **64 GB** (2x RTX 5090) | [Ollama](https://ollama.com/library/qwen3-coder-next)<br>[Hugging Face](https://huggingface.co/Qwen/Qwen3-Coder-Next) | Apache 2.0 |
| **Qwen3-Coder 30B**<br>Alibaba | Fast code generation without a thinking phase | 19 GB | **24 GB** (RTX 3090 / 4090) | [Ollama](https://ollama.com/library/qwen3-coder)<br>[Hugging Face](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct) | Apache 2.0 |
| **Devstral Small 2 24B**<br>Mistral | Multi-file edits | 15 GB | **24 GB** (RTX 3090 / 4090) | [Ollama](https://ollama.com/library/devstral-small-2)<br>[Hugging Face](https://huggingface.co/mistralai/Devstral-Small-2-24B-Instruct-2512) | Apache 2.0 |
| **Ornith 1.5**<br>Ornith AI | One coding family across several sizes | 9B: 6.6 GB<br>35B: 23 GB<br>122B: 77 GB | 9B: **8 GB**<br>35B: **32 GB**<br>122B: **96 GB** | [Ollama](https://ollama.com/library/ornith-1.5)<br>[Hugging Face](https://huggingface.co/ornith-ai/Ornith-1.5-9B) | MIT |
| **MiMo-V2.6 9B**<br>Xiaomi | Coding on small GPUs | Q4_K_M: 6.6 GB<br>Default: 8.7 GB | Q4_K_M: **8 GB**<br>Default: **12 GB** | [Ollama](https://ollama.com/library/mimo-v2.6)<br>[Hugging Face](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Distill-Qwen-9B) | MIT |

## Chat and general use

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Qwen3.8 27B**<br>Alibaba | One model for everything | 19 GB | **24 GB** (RTX 3090 / 4090) | [Ollama](https://ollama.com/library/qwen3.8)<br>[Hugging Face](https://huggingface.co/Qwen/Qwen3.8-27B) | Apache 2.0 |
| **Gemma 4**<br>Google | Everyday chat and writing with image input | 12B: 8 GB<br>26B: 19 GB<br>31B: 20 GB | 12B: **12 GB**<br>26B, 31B: **24 GB** | [Ollama](https://ollama.com/library/gemma4)<br>[Hugging Face](https://huggingface.co/google/gemma-4-12B-it) | Apache 2.0 |
| **gpt-oss**<br>OpenAI | Chat with adjustable reasoning effort | 20B: 14 GB<br>120B: 65 GB | 20B: **16 GB**<br>120B: **96 GB** | [Ollama](https://ollama.com/library/gpt-oss)<br>[Hugging Face](https://huggingface.co/openai/gpt-oss-20b) | Apache 2.0 |
| **Qwen3.5**<br>Alibaba | Finding a size that fits your machine | 4B: 4 GB<br>9B: 7.6 GB<br>27B: 20 GB<br>35B: 22 GB | 4B: **8 GB**<br>9B: **12 GB**<br>27B: **24 GB**<br>35B: **32 GB** | [Ollama](https://ollama.com/library/qwen3.5)<br>[Hugging Face](https://huggingface.co/Qwen/Qwen3.5-9B) | Apache 2.0 |
| **Ministral 3**<br>Mistral | Light assistant with 256K context | 3B: 3 GB<br>8B: 6 GB<br>14B: 9.1 GB | 3B: **4 GB**<br>8B: **8 GB**<br>14B: **12 GB** | [Ollama](https://ollama.com/library/ministral-3)<br>[Hugging Face](https://huggingface.co/mistralai/Ministral-3-14B-Instruct-2512) | Apache 2.0 |
| **Llama 3.1 8B**<br>Meta | Older, but widely supported for fine-tuning | 4.9 GB | **8 GB** (RTX 4060) | [Ollama](https://ollama.com/library/llama3.1)<br>[Hugging Face](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | Llama 3.1 |

## Agents and tool use

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Nemotron 3.5 Lightning 30B**<br>NVIDIA | Always-on personal agents | 25 GB | **32 GB** (RTX 5090) | [Ollama](https://ollama.com/library/nemotron-3.5-lightning)<br>[Hugging Face](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16) | OpenMDW 1.1 |
| **Mistral 5 Nano 95B Preview**<br>Mistral | Workflow automation, security analysis | 54 GB | **64 GB** (2x RTX 5090) | [Ollama](https://ollama.com/library/mistral-5-nano)<br>[Hugging Face](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | Mistral 5 Ecosystem |
| **Granite 4.1**<br>IBM | Business tools and structured output | 3B: 2.1 GB<br>8B: 5.3 GB<br>30B: 17 GB | 3B: **4 GB**<br>8B: **8 GB**<br>30B: **24 GB** | [Ollama](https://ollama.com/library/granite4.1)<br>[Hugging Face](https://huggingface.co/ibm-granite/granite-4.1-8b) | Apache 2.0 |
| **LFM2.5 24B-A2B**<br>Liquid AI | Fast agents, only 2B active parameters | 15 GB | **24 GB** (RTX 3090 / 4090) | [Ollama](https://ollama.com/library/lfm2.5)<br>[Hugging Face](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B) | LFM 1.0 |

## Reasoning and math

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Inkling 2 Mini 26B**<br>Thinking Machines | Hard science and math | 20 GB | **24 GB** (RTX 3090 / 4090) | [Ollama](https://ollama.com/library/inkling-2-mini)<br>[Hugging Face](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | Apache 2.0 |
| **gpt-oss 20B**<br>OpenAI | Reasoning on 16 GB | 14 GB | **16 GB** (RTX 4060 Ti 16GB) | [Ollama](https://ollama.com/library/gpt-oss)<br>[Hugging Face](https://huggingface.co/openai/gpt-oss-20b) | Apache 2.0 |
| **DeepSeek-R1 distills**<br>DeepSeek | Studying step-by-step reasoning; older | 8B: 5.2 GB<br>14B: 9 GB<br>32B: 20 GB | 8B: **8 GB**<br>14B: **12 GB**<br>32B: **24 GB** | [Ollama](https://ollama.com/library/deepseek-r1)<br>[Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-14B) | MIT |
| **Phi-4 14B**<br>Microsoft | Math and logic; older, 16K context | 9.1 GB | **12 GB** (RTX 3060 12GB) | [Ollama](https://ollama.com/library/phi4)<br>[Hugging Face](https://huggingface.co/microsoft/phi-4) | MIT |

## Vision

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Qwen3.8 27B**<br>Alibaba | Images, video and computer use | 19 GB | **24 GB** (RTX 3090 / 4090) | [Ollama](https://ollama.com/library/qwen3.8)<br>[Hugging Face](https://huggingface.co/Qwen/Qwen3.8-27B) | Apache 2.0 |
| **Qwen3-VL**<br>Alibaba | Image understanding at many sizes | 2B: 1.9 GB<br>4B: 3.3 GB<br>8B: 6.2 GB<br>32B: 21 GB | 2B, 4B: **4 GB**<br>8B: **8 GB**<br>32B: **32 GB** | [Ollama](https://ollama.com/library/qwen3-vl)<br>[Hugging Face](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct) | Apache 2.0 |
| **Molmo 3**<br>Ai2 | Multi-image, 3D and spatial tasks | 4B: 4.5 GB<br>8B: 7.4 GB | 4B: **8 GB**<br>8B: **12 GB** | [Ollama](https://ollama.com/library/molmo3)<br>[Hugging Face](https://huggingface.co/allenai/Molmo3-8B) | Apache 2.0 |
| **MolmoWeb 2**<br>Ai2 | Browser agents that read screenshots | 2B: 2.6 GB<br>4B: 4.4 GB<br>9B: 9.8 GB<br>27B: 23 GB | 2B: **4 GB**<br>4B: **8 GB**<br>9B: **12 GB**<br>27B: **32 GB** | [Ollama](https://ollama.com/library/molmoweb2)<br>[Hugging Face](https://huggingface.co/allenai/molmoweb2_9B) | Apache 2.0 |
| **MiniCPM-o 5.5 (Q4_K_M)**<br>OpenBMB | Any-to-any multimodal use | 21.2 GB | **32 GB** (RTX 5090) | [Hugging Face](https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf) | Apache 2.0 |

## OCR and documents

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **GLM-OCR**<br>Z.ai | OCR on a small GPU | 2.7 GB | **4 GB** (GTX 1650) | [Ollama](https://ollama.com/library/glm-ocr)<br>[Hugging Face](https://huggingface.co/zai-org/GLM-OCR) | MIT |
| **DeepSeek-OCR**<br>DeepSeek | Turning pages into Markdown | 6.7 GB | **8 GB** (RTX 4060) | [Ollama](https://ollama.com/library/deepseek-ocr)<br>[Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-OCR) | MIT |
| **Granite Docling v2 2B**<br>IBM | Document conversion pipelines | 5.4 GB | **8 GB** (RTX 4060) | [Hugging Face](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | Apache 2.0 |
| **Unlimited-OCR**<br>Baidu | A popular recent OCR alternative | 13.3 GB | **16 GB** (RTX 4060 Ti 16GB) | [Hugging Face](https://huggingface.co/baidu/Unlimited-OCR) | MIT |

## Small devices

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **LFM3 1.7B**<br>Liquid AI | Tool calling on phones and laptops; not for agentic coding | 1.7 GB | **4 GB** (GTX 1650) | [Ollama](https://ollama.com/library/lfm3)<br>[Hugging Face](https://huggingface.co/LiquidAI/LFM3-1.7B) | LFM 1.0 |
| **Qwen3.5 small**<br>Alibaba | Small models that also read images | 0.8B: 1.3 GB<br>2B: 3.1 GB<br>4B: 4 GB | 0.8B, 2B: **4 GB**<br>4B: **8 GB** | [Ollama](https://ollama.com/library/qwen3.5)<br>[Hugging Face](https://huggingface.co/Qwen/Qwen3.5-4B) | Apache 2.0 |
| **Gemma 4 E2B (QAT)**<br>Google | On-device multimodal assistant | 4.3 GB | **8 GB** (RTX 4060) | [Ollama](https://ollama.com/library/gemma4)<br>[Hugging Face](https://huggingface.co/google/gemma-4-E2B-it) | Apache 2.0 |
| **MiniCPM5 2B (Q4_K_M)**<br>OpenBMB | Compact text model | 1.6 GB | **4 GB** (GTX 1650) | [Hugging Face](https://huggingface.co/openbmb/MiniCPM5-2B-GGUF) | Apache 2.0 |
| **Granite 4.0 H 350M**<br>IBM | Simple extraction and routing | 366 MB | **4 GB** (GTX 1650) | [Ollama](https://ollama.com/library/granite4)<br>[Hugging Face](https://huggingface.co/ibm-granite/granite-4.0-h-350m) | Apache 2.0 |
| **Llama 3.2**<br>Meta | Older, but widely supported | 1B: 1.3 GB<br>3B: 2 GB | 1B, 3B: **4 GB** | [Ollama](https://ollama.com/library/llama3.2)<br>[Hugging Face](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) | Llama 3.2 |

## Translation

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **TranslateGemma**<br>Google | Dedicated translation | 4B: 3.3 GB<br>12B: 8.1 GB<br>27B: 17 GB | 4B: **4 GB**<br>12B: **12 GB**<br>27B: **24 GB** | [Ollama](https://ollama.com/library/translategemma)<br>[Hugging Face](https://huggingface.co/google/translategemma-12b-it) | Gemma |
| **Hy-MT3 1.8B (Q4_K_M)**<br>Tencent | Lightweight translation | 1.3 GB | **4 GB** (GTX 1650) | [Hugging Face](https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF) | Apache 2.0 |

## RAG and embeddings

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Qwen3-Embedding**<br>Alibaba | Default choice for RAG | 0.6B: 639 MB<br>4B: 2.5 GB<br>8B: 4.7 GB | 0.6B, 4B: **4 GB**<br>8B: **8 GB** | [Ollama](https://ollama.com/library/qwen3-embedding)<br>[Hugging Face](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) | Apache 2.0 |
| **BGE-M3**<br>BAAI | Multilingual search | 1.2 GB | **4 GB** (GTX 1650) | [Ollama](https://ollama.com/library/bge-m3)<br>[Hugging Face](https://huggingface.co/BAAI/bge-m3) | MIT |
| **EmbeddingGemma 2**<br>Google | Recent compact embedding model | 1.5 GB | **4 GB** (GTX 1650) | [Hugging Face](https://huggingface.co/google/embeddinggemma-2) | Apache 2.0 |
| **Nomic Embed Text v1.5**<br>Nomic | Very small footprint | 274 MB | **4 GB** (GTX 1650) | [Ollama](https://ollama.com/library/nomic-embed-text)<br>[Hugging Face](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5) | Apache 2.0 |
| **Qwen3-Reranker 0.6B**<br>Alibaba | Reordering search results | 1.2 GB | **4 GB** (GTX 1650) | [Hugging Face](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B) | Apache 2.0 |

These models turn text into vectors for search. They do not chat.

## Speech

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Whisper large-v3-turbo**<br>OpenAI | Speech to text, broad tool support | 1.6 GB | **4 GB** (GTX 1650) | [Hugging Face](https://huggingface.co/openai/whisper-large-v3-turbo) | MIT |
| **Cohere Transcribe 2.0**<br>Cohere | Speech to text, recent Whisper alternative | 4.3 GB | **8 GB** (RTX 4060) | [Hugging Face](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | Apache 2.0 |
| **Parakeet TDT 0.6B v3 (Q8 GGUF)**<br>NVIDIA | Speech to text, small and fast | 700 MB | **4 GB** (GTX 1650) | [Hugging Face](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | CC BY 4.0 |
| **Qwen3-TTS 1.7B**<br>Alibaba | Text to speech with custom voices | 4.5 GB | **8 GB** (RTX 4060) | [Hugging Face](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) | Apache 2.0 |
| **VoxCPM2**<br>OpenBMB | Text to speech, open voice generation | 5 GB | **8 GB** (RTX 4060) | [Hugging Face](https://huggingface.co/openbmb/VoxCPM2) | Apache 2.0 |

Clone a voice only with that person's permission.

## Medical research

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **MedGemma 2**<br>Google | Building and testing health applications | E4B: 7.5 GB<br>26B: 19 GB | E4B: **12 GB**<br>26B: **24 GB** | [Ollama](https://ollama.com/library/medgemma2)<br>[Hugging Face](https://huggingface.co/google/medgemma-2-E4B-it) | Health AI Developer Foundations |

Do not use a local model as a substitute for a doctor.

## Open research

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Olmo 3**<br>Ai2 | Studying how a model was trained | 7B: 4.5 GB<br>32B: 19 GB | 7B: **8 GB**<br>32B: **24 GB** | [Ollama](https://ollama.com/library/olmo-3)<br>[Hugging Face](https://huggingface.co/allenai/Olmo-3-7B-Think) | Apache 2.0 |
| **SmolLM3 3B**<br>Hugging Face | Learning and fine-tuning experiments | 6.2 GB | **8 GB** (RTX 4060) | [Hugging Face](https://huggingface.co/HuggingFaceTB/SmolLM3-3B) | Apache 2.0 |

## Server-class models

Too large for a normal PC. The GPU column is the smallest common setup that holds the files with some room left.

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **DeepSeek-V4.1-Flash-1214**<br>DeepSeek | Coding agents | 510 GB | **8x H100 80GB** | [Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | MIT |
| **GLM-5.3-Flash**<br>Z.ai | Coding with image and video input | 328 GB | **4x H200 141GB** | [Hugging Face](https://huggingface.co/zai-org/GLM-5.3-Flash) | MIT |
| **GLM-5.4 (FP8)**<br>Z.ai | Z.ai's flagship for coding | 757 GB | **8x H200 141GB** | [Hugging Face](https://huggingface.co/zai-org/GLM-5.4-FP8) | Custom |
| **Kimi K3.1 Pro**<br>Moonshot AI | Coding, 3D and finance | 1561 GB | **16x H200 141GB** | [Hugging Face](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) | Custom |
| **Inkling 2 Small**<br>Thinking Machines | Agentic coding and knowledge work | 394 GB | **4x H200 141GB** | [Hugging Face](https://huggingface.co/thinkingmachines/Inkling-2-Small) | Apache 2.0 |
| **Mistral 5 Flash Preview**<br>Mistral | Self-hosted company agents | 258 GB | **4x H100 80GB** | [Hugging Face](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | Mistral 5 Ecosystem |
| **Hy4.1 flash (INT4)**<br>Tencent | Office work and frontend development | 215 GB | **4x H100 80GB** | [Hugging Face](https://huggingface.co/tencent/Hy4.1-flash-INT4) | Tencent Hy |
| **Ergo**<br>Amazon | Software engineering | 626 GB | **8x H200 141GB** | [Hugging Face](https://huggingface.co/Amazon-FMR/Ergo) | Amazon Ergo |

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
2. Copy a command from [Pick by GPU](#pick-by-gpu) and run it in a terminal.

The first run downloads the model. After that it works offline.

## Before commercial use

Open weights does not always mean open source. Apache 2.0 and MIT are permissive. The Llama, Gemma, LFM, Mistral 5 Ecosystem, Tencent Hy, Amazon Ergo and Health AI licenses, and the custom GLM-5.4 and Kimi licenses, add their own terms. Read the license on the model page first.

"Best for" labels are editorial picks from model cards, published benchmarks and size. The models were not tested for this guide.

## Contributing

Open an issue or pull request with the official model link, license, download size and what the model is best for.
