<h1 align="center">Local LLM Guide</h1>

<p align="center"><img src="logos.svg" alt="Logos of Qwen, Meta, DeepSeek, Gemma, gpt-oss, Mistral, Nemotron, GLM, Kimi, MiMo, Granite and Phi" width="100%"></p>

<p align="center">Open-weight AI models you can run on your own computer, with what each one is best for, the GPU it fits, and where to download it.</p>

<p align="center"><b><a href="#pick-by-gpu">Pick by GPU</a></b> · <a href="#coding">Coding</a> · <a href="#chat-and-general-use">Chat and general use</a> · <a href="#agents-and-tool-use">Agents and tool use</a> · <a href="#reasoning-and-math">Reasoning and math</a> · <a href="#vision">Vision</a> · <a href="#ocr-and-documents">OCR and documents</a> · <a href="#small-devices">Small devices</a> · <a href="#translation">Translation</a> · <a href="#rag-and-embeddings">RAG and embeddings</a> · <a href="#speech">Speech</a> · <a href="#medical-research">Medical research</a> · <a href="#open-research">Open research</a> · <a href="#uncensored-models">Uncensored</a> · <a href="#server-class-models">Server-class</a> · <a href="#benchmarks">Benchmarks</a> · <a href="#tools-to-run-them">Tools</a> · <a href="#how-to-run-a-model">How to run</a></p>

<p align="center"><sub>Last checked: 2026-12-30</sub></p>

---

## Pick by GPU

Find your GPU memory, pick a model, then follow [How to run a model](#how-to-run-a-model).

| GPU memory | Example GPUs | Best for coding | Best for general use |
| --- | --- | --- | --- |
| **4&nbsp;GB** | GTX 1650, RTX 3050 4GB | Not recommended | **LFM3 1.7B** (1.7&nbsp;GB)<br>[Ollama](https://ollama.com/library/lfm3)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/LiquidAI/LFM3-1.7B) |
| **8&nbsp;GB** | RTX 3060 Ti, RTX 4060 | **MiMo-V2.6 9B Q4_K_M** (6.6&nbsp;GB)<br>[Ollama](https://ollama.com/library/mimo-v2.6:9b-q4_K_M)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Distill-Qwen-9B) | **Qwen3.5 4B** (4&nbsp;GB)<br>[Ollama](https://ollama.com/library/qwen3.5:4b)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3.5-4B) |
| **12&nbsp;GB** | RTX 3060 12GB, RTX 4070 | **MiMo-V2.6 9B** (8.7&nbsp;GB)<br>[Ollama](https://ollama.com/library/mimo-v2.6)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Distill-Qwen-9B) | **Gemma 4 12B** (8&nbsp;GB)<br>[Ollama](https://ollama.com/library/gemma4:12b)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/google/gemma-4-12B-it) |
| **16&nbsp;GB** | RTX 4060 Ti 16GB, RTX 4080 | **MiMo-V2.6 9B** (8.7&nbsp;GB)<br>[Ollama](https://ollama.com/library/mimo-v2.6)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Distill-Qwen-9B) | **gpt-oss 20B** (14&nbsp;GB)<br>[Ollama](https://ollama.com/library/gpt-oss:20b)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/openai/gpt-oss-20b) |
| **24&nbsp;GB** | RTX 3090, RTX 4090 | **Muse Glimmer 1.5 30B** (19&nbsp;GB)<br>[Ollama](https://ollama.com/library/muse-glimmer-1.5)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | **Qwen3.8 27B** (19&nbsp;GB)<br>[Ollama](https://ollama.com/library/qwen3.8)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3.8-27B) |
| **32&nbsp;GB** | RTX 5090 | **Flint 1.1 40B** (24&nbsp;GB)<br>[Ollama](https://ollama.com/library/flint-1.1)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/RecursiveSI/flint-v1.1) | **Nemotron 3.5 Lightning 30B** (25&nbsp;GB)<br>[Ollama](https://ollama.com/library/nemotron-3.5-lightning)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16) |
| **48&nbsp;GB** | 2x RTX 3090, RTX 6000 Ada | **Qwen4 35B-A3B** (37&nbsp;GB)<br>[Ollama](https://ollama.com/library/qwen4)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen4-35B-A3B) | **Qwen4 35B-A3B** (37&nbsp;GB)<br>[Ollama](https://ollama.com/library/qwen4)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen4-35B-A3B) |
| **64&nbsp;GB** | 2x RTX 5090 | **Qwen3-Coder-Next 80B** (52&nbsp;GB)<br>[Ollama](https://ollama.com/library/qwen3-coder-next)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3-Coder-Next) | **Mistral 5 Nano 95B** (54&nbsp;GB)<br>[Ollama](https://ollama.com/library/mistral-5-nano)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) |
| **96&nbsp;GB** | RTX PRO 6000 Blackwell | **Ornith 1.5 122B** (77&nbsp;GB)<br>[Ollama](https://ollama.com/library/ornith-1.5:122b)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/ornith-ai/Ornith-1.5-122B) | **gpt-oss 120B** (65&nbsp;GB)<br>[Ollama](https://ollama.com/library/gpt-oss:120b)&nbsp;·&nbsp;[Hugging&nbsp;Face](https://huggingface.co/openai/gpt-oss-120b) |

**How the GPU fit works:** it is an estimate from the download size, plus some room for context. Long contexts need more memory. A smaller GPU can still run many of these in Ollama, LM Studio, Jan, llama.cpp or KoboldCpp, but part of the model moves to the CPU and it gets slower. AMD cards with the same memory also work where your tool supports them. On a Mac, use unified memory and leave some for macOS.

**About the downloads:** links go to the Ollama library or to the model maker's own Hugging Face page. The one exception is [Uncensored models](#uncensored-models), which come from community uploaders. Sizes are for the Ollama version when there is one, and for the Hugging Face files otherwise. For model families, the Hugging Face link opens one size. The maker's page lists the rest.

## Coding

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Muse Glimmer 1.5 30B**<br>Meta | Agentic coding on one GPU | 19&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Ollama](https://ollama.com/library/muse-glimmer-1.5)<br>[Hugging&nbsp;Face](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | Apache 2.0 |
| **Qwen3.8 27B**<br>Alibaba | Repository work, web UI from screenshots | 19&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Ollama](https://ollama.com/library/qwen3.8)<br>[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3.8-27B) | Apache 2.0 |
| **Inkling 2 Mini 26B**<br>Thinking Machines | Bug fixing and research with tools | 20&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Ollama](https://ollama.com/library/inkling-2-mini)<br>[Hugging&nbsp;Face](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | Apache 2.0 |
| **Flint 1.1 40B**<br>Recursive | Coding inside Claude Code, Codex or Cline | 24&nbsp;GB | **32&nbsp;GB**<br>RTX&nbsp;5090 | [Ollama](https://ollama.com/library/flint-1.1)<br>[Hugging&nbsp;Face](https://huggingface.co/RecursiveSI/flint-v1.1) | Apache 2.0 |
| **Qwen4 35B-A3B**<br>Alibaba | Large codebases, 1M context | 37&nbsp;GB | **48&nbsp;GB**<br>2x&nbsp;RTX&nbsp;3090 | [Ollama](https://ollama.com/library/qwen4)<br>[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Apache 2.0 |
| **Ripple 65B Preview**<br>Ricursive | Terminal-based coding agents | 46&nbsp;GB | **64&nbsp;GB**<br>2x&nbsp;RTX&nbsp;5090 | [Ollama](https://ollama.com/library/ripple-preview)<br>[Hugging&nbsp;Face](https://huggingface.co/ricursiveAI/Ripple-65B-Preview) | Apache 2.0 |
| **Qwen3-Coder-Next 80B**<br>Alibaba | Coding on 64 GB machines | 52&nbsp;GB | **64&nbsp;GB**<br>2x&nbsp;RTX&nbsp;5090 | [Ollama](https://ollama.com/library/qwen3-coder-next)<br>[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3-Coder-Next) | Apache 2.0 |
| **Qwen3-Coder 30B**<br>Alibaba | Fast code generation without a thinking phase | 19&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Ollama](https://ollama.com/library/qwen3-coder)<br>[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct) | Apache 2.0 |
| **Devstral Small 2 24B**<br>Mistral | Multi-file edits | 15&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Ollama](https://ollama.com/library/devstral-small-2)<br>[Hugging&nbsp;Face](https://huggingface.co/mistralai/Devstral-Small-2-24B-Instruct-2512) | Apache 2.0 |
| **Ornith 1.5**<br>Ornith AI | One coding family across several sizes | 9B:&nbsp;6.6&nbsp;GB<br>35B:&nbsp;23&nbsp;GB<br>122B:&nbsp;77&nbsp;GB | 9B:&nbsp;**8&nbsp;GB**<br>35B:&nbsp;**32&nbsp;GB**<br>122B:&nbsp;**96&nbsp;GB** | [Ollama](https://ollama.com/library/ornith-1.5)<br>[Hugging&nbsp;Face](https://huggingface.co/ornith-ai/Ornith-1.5-9B) | MIT |
| **MiMo-V2.6 9B**<br>Xiaomi | Coding on small GPUs | Q4_K_M:&nbsp;6.6&nbsp;GB<br>Default:&nbsp;8.7&nbsp;GB | Q4_K_M:&nbsp;**8&nbsp;GB**<br>Default:&nbsp;**12&nbsp;GB** | [Ollama](https://ollama.com/library/mimo-v2.6)<br>[Hugging&nbsp;Face](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Distill-Qwen-9B) | MIT |
| **GLM-4.7-Flash**<br>Z.ai | Coding and tool use on one GPU | 19&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Ollama](https://ollama.com/library/glm-4.7-flash)<br>[Hugging&nbsp;Face](https://huggingface.co/zai-org/GLM-4.7-Flash) | MIT |

## Chat and general use

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Qwen3.8 27B**<br>Alibaba | One model for everything | 19&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Ollama](https://ollama.com/library/qwen3.8)<br>[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3.8-27B) | Apache 2.0 |
| **Gemma 4**<br>Google | Everyday chat and writing with image input | 12B:&nbsp;8&nbsp;GB<br>26B:&nbsp;19&nbsp;GB<br>31B:&nbsp;20&nbsp;GB | 12B:&nbsp;**12&nbsp;GB**<br>26B,&nbsp;31B:&nbsp;**24&nbsp;GB** | [Ollama](https://ollama.com/library/gemma4)<br>[Hugging&nbsp;Face](https://huggingface.co/google/gemma-4-12B-it) | Apache 2.0 |
| **gpt-oss**<br>OpenAI | Chat with adjustable reasoning effort | 20B:&nbsp;14&nbsp;GB<br>120B:&nbsp;65&nbsp;GB | 20B:&nbsp;**16&nbsp;GB**<br>120B:&nbsp;**96&nbsp;GB** | [Ollama](https://ollama.com/library/gpt-oss)<br>[Hugging&nbsp;Face](https://huggingface.co/openai/gpt-oss-20b) | Apache 2.0 |
| **Qwen3.5**<br>Alibaba | Finding a size that fits your machine | 4B:&nbsp;4&nbsp;GB<br>9B:&nbsp;7.6&nbsp;GB<br>27B:&nbsp;20&nbsp;GB<br>35B:&nbsp;22&nbsp;GB | 4B:&nbsp;**8&nbsp;GB**<br>9B:&nbsp;**12&nbsp;GB**<br>27B:&nbsp;**24&nbsp;GB**<br>35B:&nbsp;**32&nbsp;GB** | [Ollama](https://ollama.com/library/qwen3.5)<br>[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3.5-9B) | Apache 2.0 |
| **Ministral 3**<br>Mistral | Light assistant with 256K context | 3B:&nbsp;3&nbsp;GB<br>8B:&nbsp;6&nbsp;GB<br>14B:&nbsp;9.1&nbsp;GB | 3B:&nbsp;**4&nbsp;GB**<br>8B:&nbsp;**8&nbsp;GB**<br>14B:&nbsp;**12&nbsp;GB** | [Ollama](https://ollama.com/library/ministral-3)<br>[Hugging&nbsp;Face](https://huggingface.co/mistralai/Ministral-3-14B-Instruct-2512) | Apache 2.0 |
| **Llama 3.1 8B**<br>Meta | Older, but widely supported for fine-tuning | 4.9&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Ollama](https://ollama.com/library/llama3.1)<br>[Hugging&nbsp;Face](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | Llama 3.1 |
| **MiniCPM5 15B-A2.5B (Q4_K_M)**<br>OpenBMB | Fast chat, only 2.5B active parameters | 9.1&nbsp;GB | **12&nbsp;GB**<br>RTX&nbsp;3060&nbsp;12GB | [Hugging&nbsp;Face](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF) | Apache 2.0 |

## Agents and tool use

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Nemotron 3.5 Lightning 30B**<br>NVIDIA | Always-on personal agents | 25&nbsp;GB | **32&nbsp;GB**<br>RTX&nbsp;5090 | [Ollama](https://ollama.com/library/nemotron-3.5-lightning)<br>[Hugging&nbsp;Face](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16) | OpenMDW 1.1 |
| **Mistral 5 Nano 95B Preview**<br>Mistral | Workflow automation, security analysis | 54&nbsp;GB | **64&nbsp;GB**<br>2x&nbsp;RTX&nbsp;5090 | [Ollama](https://ollama.com/library/mistral-5-nano)<br>[Hugging&nbsp;Face](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | Mistral 5 Ecosystem |
| **Granite 4.1**<br>IBM | Business tools and structured output | 3B:&nbsp;2.1&nbsp;GB<br>8B:&nbsp;5.3&nbsp;GB<br>30B:&nbsp;17&nbsp;GB | 3B:&nbsp;**4&nbsp;GB**<br>8B:&nbsp;**8&nbsp;GB**<br>30B:&nbsp;**24&nbsp;GB** | [Ollama](https://ollama.com/library/granite4.1)<br>[Hugging&nbsp;Face](https://huggingface.co/ibm-granite/granite-4.1-8b) | Apache 2.0 |
| **LFM2.5 24B-A2B**<br>Liquid AI | Fast agents, only 2B active parameters | 15&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Ollama](https://ollama.com/library/lfm2.5)<br>[Hugging&nbsp;Face](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B) | LFM 1.0 |

## Reasoning and math

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Inkling 2 Mini 26B**<br>Thinking Machines | Hard science and math | 20&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Ollama](https://ollama.com/library/inkling-2-mini)<br>[Hugging&nbsp;Face](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | Apache 2.0 |
| **gpt-oss 20B**<br>OpenAI | Reasoning on 16 GB | 14&nbsp;GB | **16&nbsp;GB**<br>RTX&nbsp;4060&nbsp;Ti&nbsp;16GB | [Ollama](https://ollama.com/library/gpt-oss)<br>[Hugging&nbsp;Face](https://huggingface.co/openai/gpt-oss-20b) | Apache 2.0 |
| **DeepSeek-R1 distills**<br>DeepSeek | Studying step-by-step reasoning; older | 8B:&nbsp;5.2&nbsp;GB<br>14B:&nbsp;9&nbsp;GB<br>32B:&nbsp;20&nbsp;GB | 8B:&nbsp;**8&nbsp;GB**<br>14B:&nbsp;**12&nbsp;GB**<br>32B:&nbsp;**24&nbsp;GB** | [Ollama](https://ollama.com/library/deepseek-r1)<br>[Hugging&nbsp;Face](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-14B) | MIT |
| **Phi-4 14B**<br>Microsoft | Math and logic; older, 16K context | 9.1&nbsp;GB | **12&nbsp;GB**<br>RTX&nbsp;3060&nbsp;12GB | [Ollama](https://ollama.com/library/phi4)<br>[Hugging&nbsp;Face](https://huggingface.co/microsoft/phi-4) | MIT |

## Vision

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Qwen3.8 27B**<br>Alibaba | Images, video and computer use | 19&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Ollama](https://ollama.com/library/qwen3.8)<br>[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3.8-27B) | Apache 2.0 |
| **Qwen3-VL**<br>Alibaba | Image understanding at many sizes | 2B:&nbsp;1.9&nbsp;GB<br>4B:&nbsp;3.3&nbsp;GB<br>8B:&nbsp;6.2&nbsp;GB<br>32B:&nbsp;21&nbsp;GB | 2B,&nbsp;4B:&nbsp;**4&nbsp;GB**<br>8B:&nbsp;**8&nbsp;GB**<br>32B:&nbsp;**32&nbsp;GB** | [Ollama](https://ollama.com/library/qwen3-vl)<br>[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct) | Apache 2.0 |
| **Molmo 3**<br>Ai2 | Multi-image, 3D and spatial tasks | 4B:&nbsp;4.5&nbsp;GB<br>8B:&nbsp;7.4&nbsp;GB | 4B:&nbsp;**8&nbsp;GB**<br>8B:&nbsp;**12&nbsp;GB** | [Ollama](https://ollama.com/library/molmo3)<br>[Hugging&nbsp;Face](https://huggingface.co/allenai/Molmo3-8B) | Apache 2.0 |
| **MolmoWeb 2**<br>Ai2 | Browser agents that read screenshots | 2B:&nbsp;2.6&nbsp;GB<br>4B:&nbsp;4.4&nbsp;GB<br>9B:&nbsp;9.8&nbsp;GB<br>27B:&nbsp;23&nbsp;GB | 2B:&nbsp;**4&nbsp;GB**<br>4B:&nbsp;**8&nbsp;GB**<br>9B:&nbsp;**12&nbsp;GB**<br>27B:&nbsp;**32&nbsp;GB** | [Ollama](https://ollama.com/library/molmoweb2)<br>[Hugging&nbsp;Face](https://huggingface.co/allenai/molmoweb2_9B) | Apache 2.0 |
| **MiniCPM-o 5.5 (Q4_K_M)**<br>OpenBMB | Any-to-any multimodal use | 21.2&nbsp;GB | **32&nbsp;GB**<br>RTX&nbsp;5090 | [Hugging&nbsp;Face](https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf) | Apache 2.0 |

## OCR and documents

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **GLM-OCR**<br>Z.ai | OCR on a small GPU | 2.7&nbsp;GB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Ollama](https://ollama.com/library/glm-ocr)<br>[Hugging&nbsp;Face](https://huggingface.co/zai-org/GLM-OCR) | MIT |
| **DeepSeek-OCR**<br>DeepSeek | Turning pages into Markdown | 6.7&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Ollama](https://ollama.com/library/deepseek-ocr)<br>[Hugging&nbsp;Face](https://huggingface.co/deepseek-ai/DeepSeek-OCR) | MIT |
| **Granite Docling v2 2B**<br>IBM | Document conversion pipelines | 5.4&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Hugging&nbsp;Face](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | Apache 2.0 |
| **Unlimited-OCR**<br>Baidu | A popular recent OCR alternative | 13.3&nbsp;GB | **16&nbsp;GB**<br>RTX&nbsp;4060&nbsp;Ti&nbsp;16GB | [Hugging&nbsp;Face](https://huggingface.co/baidu/Unlimited-OCR) | MIT |

## Small devices

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **LFM3 1.7B**<br>Liquid AI | Tool calling on phones and laptops; not for agentic coding | 1.7&nbsp;GB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Ollama](https://ollama.com/library/lfm3)<br>[Hugging&nbsp;Face](https://huggingface.co/LiquidAI/LFM3-1.7B) | LFM 1.0 |
| **Qwen3.5 small**<br>Alibaba | Small models that also read images | 0.8B:&nbsp;1.3&nbsp;GB<br>2B:&nbsp;3.1&nbsp;GB<br>4B:&nbsp;4&nbsp;GB | 0.8B,&nbsp;2B:&nbsp;**4&nbsp;GB**<br>4B:&nbsp;**8&nbsp;GB** | [Ollama](https://ollama.com/library/qwen3.5)<br>[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3.5-4B) | Apache 2.0 |
| **Gemma 4 E2B (QAT)**<br>Google | On-device multimodal assistant | 4.3&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Ollama](https://ollama.com/library/gemma4)<br>[Hugging&nbsp;Face](https://huggingface.co/google/gemma-4-E2B-it) | Apache 2.0 |
| **MiniCPM5 2B (Q4_K_M)**<br>OpenBMB | Compact text model | 1.6&nbsp;GB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Hugging&nbsp;Face](https://huggingface.co/openbmb/MiniCPM5-2B-GGUF) | Apache 2.0 |
| **Granite 4.0 H 350M**<br>IBM | Simple extraction and routing | 366&nbsp;MB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Ollama](https://ollama.com/library/granite4)<br>[Hugging&nbsp;Face](https://huggingface.co/ibm-granite/granite-4.0-h-350m) | Apache 2.0 |
| **Llama 3.2**<br>Meta | Older, but widely supported | 1B:&nbsp;1.3&nbsp;GB<br>3B:&nbsp;2&nbsp;GB | 1B,&nbsp;3B:&nbsp;**4&nbsp;GB** | [Ollama](https://ollama.com/library/llama3.2)<br>[Hugging&nbsp;Face](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) | Llama 3.2 |
| **LFM2.5 8B-A1B**<br>Liquid AI | On-device assistant and tool use | 5.2&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Ollama](https://ollama.com/library/lfm2.5)<br>[Hugging&nbsp;Face](https://huggingface.co/LiquidAI/LFM2.5-8B-A1B) | LFM 1.0 |
| **Phi-4 mini**<br>Microsoft | Light chat and simple logic; older | 2.5&nbsp;GB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Ollama](https://ollama.com/library/phi4-mini)<br>[Hugging&nbsp;Face](https://huggingface.co/microsoft/Phi-4-mini-instruct) | MIT |

## Translation

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **TranslateGemma**<br>Google | Dedicated translation | 4B:&nbsp;3.3&nbsp;GB<br>12B:&nbsp;8.1&nbsp;GB<br>27B:&nbsp;17&nbsp;GB | 4B:&nbsp;**4&nbsp;GB**<br>12B:&nbsp;**12&nbsp;GB**<br>27B:&nbsp;**24&nbsp;GB** | [Ollama](https://ollama.com/library/translategemma)<br>[Hugging&nbsp;Face](https://huggingface.co/google/translategemma-12b-it) | Gemma |
| **Hy-MT3 1.8B (Q4_K_M)**<br>Tencent | Lightweight translation | 1.3&nbsp;GB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Hugging&nbsp;Face](https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF) | Apache 2.0 |

## RAG and embeddings

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Qwen3-Embedding**<br>Alibaba | Default choice for RAG | 0.6B:&nbsp;639&nbsp;MB<br>4B:&nbsp;2.5&nbsp;GB<br>8B:&nbsp;4.7&nbsp;GB | 0.6B,&nbsp;4B:&nbsp;**4&nbsp;GB**<br>8B:&nbsp;**8&nbsp;GB** | [Ollama](https://ollama.com/library/qwen3-embedding)<br>[Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) | Apache 2.0 |
| **BGE-M3**<br>BAAI | Multilingual search | 1.2&nbsp;GB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Ollama](https://ollama.com/library/bge-m3)<br>[Hugging&nbsp;Face](https://huggingface.co/BAAI/bge-m3) | MIT |
| **EmbeddingGemma 2**<br>Google | Recent compact embedding model | 1.5&nbsp;GB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Hugging&nbsp;Face](https://huggingface.co/google/embeddinggemma-2) | Apache 2.0 |
| **Nomic Embed Text v1.5**<br>Nomic | Very small footprint | 274&nbsp;MB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Ollama](https://ollama.com/library/nomic-embed-text)<br>[Hugging&nbsp;Face](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5) | Apache 2.0 |
| **Qwen3-Reranker 0.6B**<br>Alibaba | Reordering search results | 1.2&nbsp;GB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B) | Apache 2.0 |

These models turn text into vectors for search. They do not chat.

## Speech

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Whisper large-v3-turbo**<br>OpenAI | Speech to text, broad tool support | 1.6&nbsp;GB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Hugging&nbsp;Face](https://huggingface.co/openai/whisper-large-v3-turbo) | MIT |
| **Cohere Transcribe 2.0**<br>Cohere | Speech to text, recent Whisper alternative | 4.3&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Hugging&nbsp;Face](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | Apache 2.0 |
| **Parakeet TDT 0.6B v3 (Q8 GGUF)**<br>NVIDIA | Speech to text, small and fast | 700&nbsp;MB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Hugging&nbsp;Face](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | CC BY 4.0 |
| **Qwen3-TTS 1.7B**<br>Alibaba | Text to speech with custom voices | 4.5&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Hugging&nbsp;Face](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) | Apache 2.0 |
| **VoxCPM2**<br>OpenBMB | Text to speech, open voice generation | 5&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Hugging&nbsp;Face](https://huggingface.co/openbmb/VoxCPM2) | Apache 2.0 |

Clone a voice only with that person's permission.

## Medical research

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **MedGemma 2**<br>Google | Building and testing health applications | E4B:&nbsp;7.5&nbsp;GB<br>26B:&nbsp;19&nbsp;GB | E4B:&nbsp;**12&nbsp;GB**<br>26B:&nbsp;**24&nbsp;GB** | [Ollama](https://ollama.com/library/medgemma2)<br>[Hugging&nbsp;Face](https://huggingface.co/google/medgemma-2-E4B-it) | Health AI Developer Foundations |

Do not use a local model as a substitute for a doctor.

## Open research

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Olmo 3**<br>Ai2 | Studying how a model was trained | 7B:&nbsp;4.5&nbsp;GB<br>32B:&nbsp;19&nbsp;GB | 7B:&nbsp;**8&nbsp;GB**<br>32B:&nbsp;**24&nbsp;GB** | [Ollama](https://ollama.com/library/olmo-3)<br>[Hugging&nbsp;Face](https://huggingface.co/allenai/Olmo-3-7B-Think) | Apache 2.0 |
| **SmolLM3 3B**<br>Hugging Face | Learning and fine-tuning experiments | 6.2&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Hugging&nbsp;Face](https://huggingface.co/HuggingFaceTB/SmolLM3-3B) | Apache 2.0 |

## Uncensored models

These models refuse far fewer requests. Most are community edits of the official models above, made by training or by removing the refusal behavior ("abliterated" or "heretic"). They suit fiction, security research and topics that normal models refuse too easily.

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **Qwen3.5 4B Uncensored**<br>HauhauCS | Entry-level GPUs | 2.7&nbsp;GB | **4&nbsp;GB**<br>GTX&nbsp;1650 | [Hugging&nbsp;Face](https://huggingface.co/HauhauCS/Qwen3.5-4B-Uncensored-HauhauCS-Aggressive) | Apache 2.0 |
| **Dolphin 3.0 8B**<br>Dolphin | Easy start, custom system prompts; older | 4.9&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Ollama](https://ollama.com/library/dolphin3)<br>[Hugging&nbsp;Face](https://huggingface.co/dphn/Dolphin3.0-Llama3.1-8B-GGUF) | Llama 3.1 |
| **Gemma 4 E4B Uncensored**<br>HauhauCS | Chat with image input | 5.3&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Hugging&nbsp;Face](https://huggingface.co/HauhauCS/Gemma-4-E4B-Uncensored-HauhauCS-Aggressive) | Gemma |
| **Qwen3.5 9B Uncensored**<br>HauhauCS | Best all-round pick for 8 GB | 5.6&nbsp;GB | **8&nbsp;GB**<br>RTX&nbsp;4060 | [Hugging&nbsp;Face](https://huggingface.co/HauhauCS/Qwen3.5-9B-Uncensored-HauhauCS-Aggressive) | Apache 2.0 |
| **Gemma 4 12B Uncensored**<br>HauhauCS | Chat and creative writing | 7.4&nbsp;GB | **12&nbsp;GB**<br>RTX&nbsp;3060&nbsp;12GB | [Hugging&nbsp;Face](https://huggingface.co/HauhauCS/Gemma4-12B-QAT-Uncensored-HauhauCS-Balanced) | Gemma |
| **gpt-oss 20B Heretic (IQ4_NL)**<br>p-e-w, GGUF by bartowski | Reasoning on 16 GB | 11.6&nbsp;GB | **16&nbsp;GB**<br>RTX&nbsp;4060&nbsp;Ti&nbsp;16GB | [Hugging&nbsp;Face](https://huggingface.co/bartowski/p-e-w_gpt-oss-20b-heretic-GGUF) | Apache 2.0 |
| **Dolphin Mistral 24B Venice**<br>Dolphin and Venice.ai, GGUF by bartowski | Following your own system prompt | 14.3&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Hugging&nbsp;Face](https://huggingface.co/bartowski/cognitivecomputations_Dolphin-Mistral-24B-Venice-Edition-GGUF) | Apache 2.0 |
| **LFM2.5 24B-A2B Uncensored**<br>AtomicChat | Speed, only 2B active parameters | 15.4&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Hugging&nbsp;Face](https://huggingface.co/AtomicChat/LFM2.5-24B-A2B-Uncensored-GGUF) | LFM 1.0 |
| **Qwen3.8 27B Uncensored**<br>JonathanColetti | Best all-round pick for 24 GB | 16.8&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Hugging&nbsp;Face](https://huggingface.co/JonathanColetti/Qwen3.8-27B-Uncensored-GGUF) | Apache 2.0 |
| **Muse Glimmer 1.5 30B Uncensored**<br>AtomicChat | Coding and agents; its maker calls it experimental | 16.9&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Hugging&nbsp;Face](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | Apache 2.0 |
| **Gemma 4 31B ARA Heretic**<br>richardyoung, GGUF by mradermacher | Long-form writing | 18.7&nbsp;GB | **24&nbsp;GB**<br>RTX&nbsp;3090 /<br>4090 | [Hugging&nbsp;Face](https://huggingface.co/mradermacher/gemma-4-31B-it-ARA-heretic-GGUF) | Apache 2.0 |
| **Hermes 4.3 36B**<br>Nous Research | Steerable assistant; less restricted, not fully uncensored | 21.8&nbsp;GB | **32&nbsp;GB**<br>RTX&nbsp;5090 | [Hugging&nbsp;Face](https://huggingface.co/NousResearch/Hermes-4.3-36B-GGUF) | Apache 2.0 |
| **Qwen4 35B-A3B Uncensored**<br>AtomicChat | Long context and multi-step work | 38.6&nbsp;GB | **48&nbsp;GB**<br>2x&nbsp;RTX&nbsp;3090 | [Hugging&nbsp;Face](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | Apache 2.0 |

Sizes are for the Q4_K_M file unless the name says otherwise. Image input needs an extra `mmproj` file from the same page.

**How to run them:** follow the steps for [LM Studio](#lm-studio), [llama.cpp](#llamacpp) or [KoboldCpp](#koboldcpp). For example:

```shell
llama-server -hf HauhauCS/Qwen3.5-9B-Uncensored-HauhauCS-Aggressive:Q4_K_M
```

**Before you use one:**

- The links go to the community uploaders, not to Alibaba, Google, Meta or OpenAI. Those companies do not support these versions.
- Uncensored does not mean more accurate. The model can give false or dangerous answers with confidence, and an edit can reduce quality.
- You are responsible for what you make with it. The law and the original license still apply.
- Do not put one in a public app or give it to children without your own safety filter.

## Server-class models

Too large for a normal PC. The GPU column is the smallest common setup that holds the files with some room left.

| Model | Best for | Size | Best-fit GPU | Download | License |
| --- | --- | --- | --- | --- | --- |
| **DeepSeek-V4.1-Flash-1214**<br>DeepSeek | Coding agents | 510&nbsp;GB | **8x&nbsp;H100 80GB** | [Hugging&nbsp;Face](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | MIT |
| **GLM-5.3-Flash**<br>Z.ai | Coding with image and video input | 328&nbsp;GB | **4x&nbsp;H200 141GB** | [Hugging&nbsp;Face](https://huggingface.co/zai-org/GLM-5.3-Flash) | MIT |
| **GLM-5.4 (FP8)**<br>Z.ai | Z.ai's flagship for coding | 757&nbsp;GB | **8x&nbsp;H200 141GB** | [Hugging&nbsp;Face](https://huggingface.co/zai-org/GLM-5.4-FP8) | Custom |
| **Kimi K3.1 Pro**<br>Moonshot AI | Coding, 3D and finance | 1561&nbsp;GB | **16x&nbsp;H200 141GB** | [Hugging&nbsp;Face](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) | Custom |
| **Inkling 2 Small**<br>Thinking Machines | Agentic coding and knowledge work | 394&nbsp;GB | **4x&nbsp;H200 141GB** | [Hugging&nbsp;Face](https://huggingface.co/thinkingmachines/Inkling-2-Small) | Apache 2.0 |
| **Mistral 5 Flash Preview**<br>Mistral | Self-hosted company agents | 258&nbsp;GB | **4x&nbsp;H100 80GB** | [Hugging&nbsp;Face](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | Mistral 5 Ecosystem |
| **Hy4.1 flash (INT4)**<br>Tencent | Office work and frontend development | 215&nbsp;GB | **4x&nbsp;H100 80GB** | [Hugging&nbsp;Face](https://huggingface.co/tencent/Hy4.1-flash-INT4) | Tencent Hy |
| **Ergo**<br>Amazon | Software engineering | 626&nbsp;GB | **8x&nbsp;H200 141GB** | [Hugging&nbsp;Face](https://huggingface.co/Amazon-FMR/Ergo) | Amazon Ergo |
| **MiMo-V2.6-Flash-RL**<br>Xiaomi | Coding and agents under a permissive license | 178&nbsp;GB | **4x&nbsp;H100 80GB** | [Hugging&nbsp;Face](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Flash-RL) | MIT |
| **MiniMax-M3.1-Flash**<br>MiniMax | Multimodal agents | 252&nbsp;GB | **4x&nbsp;H100 80GB** | [Hugging&nbsp;Face](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash) | MiniMax Community |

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

## Before commercial use

Open weights does not always mean open source. Apache 2.0 and MIT are permissive. The Llama, Gemma, LFM, Mistral 5 Ecosystem, Tencent Hy, Amazon Ergo and Health AI licenses, and the custom GLM-5.4 and Kimi licenses, add their own terms. Read the license on the model page first.

"Best for" labels are editorial picks from model cards, published benchmarks and size. The models were not tested for this guide.

## Contributing

Open an issue or pull request with the official model link, license, download size and what the model is best for.

## How to run a model

Choose one app. You do not need all of them.

| App | Choose it if | Works on |
| --- | --- | --- |
| [LM Studio](#lm-studio) | You want a normal app with buttons | Windows, macOS, Linux |
| [Jan](#jan) | You want an open-source app | Windows, macOS, Linux |
| [Ollama](#ollama) | You want one short command | Windows, macOS, Linux |
| [llama.cpp](#llamacpp) | You want full control | Windows, macOS, Linux |
| [KoboldCpp](#koboldcpp) | You want one file and no installation | Windows, macOS, Linux |
| [MLX LM](#mlx-lm) | You have a Mac with Apple Silicon | macOS |
| [vLLM](#vllm) | You serve many users from a GPU server | Linux |

**File types:** LM Studio, Jan, llama.cpp and KoboldCpp use **GGUF** files. If a model's Hugging Face page has no GGUF file, look for a separate GGUF page from the same maker. Very new models may need the latest version of your app.

### LM Studio

1. Download it from [lmstudio.ai/download](https://lmstudio.ai/download) and install it.
2. Open the **Discover** tab and search for a model, for example `gemma 4 12b`.
3. Download a version smaller than your GPU memory.
4. Open the **Chat** tab, select the model in the model loader, and start chatting.

### Jan

1. Download it from [jan.ai/download](https://jan.ai/download) and install it.
2. Open Jan. It downloads a default model on first launch.
3. For another model, open **Hub** in the left sidebar, search, and click **Download**.
4. Select the model in the chat's model selector and start chatting.

### Ollama

1. Download it from [ollama.com/download](https://ollama.com/download) and install it.
2. Open a terminal.
3. Run a model. The first run downloads it:

   ```shell
   ollama run gemma4:12b
   ```

4. Type your message. Type `/bye` to exit.

For another model, open its Ollama link in this guide and use the name shown there.

### llama.cpp

1. Install it.

   Windows:

   ```shell
   winget install llama.cpp
   ```

   macOS or Linux, with Homebrew:

   ```shell
   brew install llama.cpp
   ```

2. Open a new terminal and start a model. This one is a 7 GB file from Google:

   ```shell
   llama-server -hf google/gemma-4-12B-it-qat-q4_0-gguf
   ```

3. Open the address shown in the terminal and start chatting. The current default is `http://localhost:9931`.

### KoboldCpp

1. Download the file for your system from the [official releases page](https://github.com/LostRuins/koboldcpp/releases/latest). On Windows, choose `koboldcpp.exe`, or `koboldcpp-nocuda.exe` if you do not have an NVIDIA GPU.
2. Download a GGUF model, for example [Gemma 4 12B](https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf/tree/main).
3. Open KoboldCpp, select the model in **GGUF Text Model**, and launch.
4. Open `http://localhost:5001` in your browser.

Use only the GitHub page above. The KoboldCpp project warns that `koboldcpp.com` and `koboldcpp.cc` are fake sites.

### MLX LM

1. Install Python, then run:

   ```shell
   pip install mlx-lm
   ```

2. Start a chat. This model is a 4.6 GB community conversion of Qwen3 8B:

   ```shell
   mlx_lm.chat --model mlx-community/Qwen3-8B-4bit
   ```

### vLLM

1. On Linux with an NVIDIA GPU, install [uv](https://docs.astral.sh/uv/).
2. Create an environment and install vLLM:

   ```shell
   uv venv --python 3.12 --seed
   source .venv/bin/activate
   uv pip install vllm --torch-backend=auto
   ```

3. Start the server:

   ```shell
   vllm serve openai/gpt-oss-20b
   ```

4. Connect your app to the OpenAI-compatible API at `http://localhost:8000/v1`.

---

<sub>Logos come from [Lobe Icons](https://github.com/lobehub/lobe-icons) (MIT). They are trademarks of their owners, who do not endorse this guide.</sub>
