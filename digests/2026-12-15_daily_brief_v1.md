# Daily AI Research Digest
*Generated on: December 15, 2026 at 00:28*

### OpenAI

* **Skydive Real-Time Mac Operations**: OpenAI introduced *Skydive*, a system that allows ChatGPT to observe and operate a macOS environment in real time via typed or voice-guided instruction channels ([OpenAI](https://openai.com/index/meet-skydive)).
* **Flagship Model Release**: Released **GPT-6.3 Astra**, positioned as the new flagship model designed for complex workloads ([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra)).
* **Protein Design & Molecular Science**: GPT-6 models demonstrated intrinsic protein-design capabilities, generating functional structures and sequences verified via lab binding assays across five targets ([OpenAI](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities)). Additionally, *CryoAnalysisBench* demonstrated GPT-6.2 Astra matching expert-level reconstructions on cryo-EM structural tasks ([OpenAI](https://openai.com/index/reconstructing-molecular-structures-with-ai)).
* **Cybersecurity Agents & Hardening**: Introduced **GPT-6 Cyber**, a model engineered to detect exploitable vulnerabilities and formulate verified patches within authorized operational boundaries ([OpenAI](https://openai.com/index/introducing-gpt-6-cyber)). Alongside this, OpenAI detailed an autonomous pipeline that successfully surfaced, validated, and patched 948 local privilege-escalation vulnerabilities in the Linux kernel ([OpenAI](https://openai.com/index/a-thousand-fewer-paths-to-root)).
* **Git Architecture at Scale**: Published details on *Pando*, a Git-compatible storage and version-control backend custom-built to handle the massive code-generation scale driven by Codex agents ([OpenAI](https://openai.com/index/scaling-git-at-openai)).
* **Storage Infrastructure**: Outlined the scaling of *Habitat*, detailing a multi-tenant, globally cached architecture backed by Azure Cosmos DB that delivers 12× faster reads for over 1 billion ChatGPT users ([OpenAI](https://openai.com/index/scaling-storage-one-billion-users-part-two)).
* **Hardware & Silicon Integration**: OpenAI models were utilized to optimize circuits for Jalapeño silicon and refine RISC‑V core layouts, showcasing advancements in AI-driven chip design ([OpenAI](https://openai.com/index/advancing-chip-design-with-our-models)).
* **API Additions & Model Variants**: Introduced **GPT-6.2 Astra and Sol** focusing on professional outputs and computer-use efficiency ([OpenAI](https://openai.com/index/introducing-gpt-6-2-astra-sol)), **GPT-6.1 Sol** offering near-Astra coding/agentic intelligence at 20% of standard token pricing ([OpenAI](https://openai.com/index/introducing-gpt-6-1-sol)), **GPT-6.1 Terra** for scalable computer use ([OpenAI](https://openai.com/index/introducing-gpt-6-1-terra)), and the **Decisions API** for low-cost, low-latency application logic ([OpenAI](https://openai.com/index/decisions-api)).
* **Ecosystem & Infrastructure Tools**: Launched *ChatGPT Wallet* to enable agentic purchases with human approval ([OpenAI](https://openai.com/index/introducing-chatgpt-wallet)), *Shirudo* (an open-source Linux runtime for system protection during live patching, built with Cisco) ([OpenAI](https://openai.com/index/introducing-shirudo)), and *Control Room* for central tracking and emergency termination of model workloads across research clusters ([OpenAI](https://openai.com/index/control-room)).

---

### Google AI

* **SynthID and Content Credentials**: Google updated the SynthID Detector to natively evaluate C2PA Content Credentials and launched the new Verify AI API ([Google AI](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/)).
* **Coding Agent Integration**: Opened eligibility to use Google AI Ultra plans directly inside third-party developer coding agents, including Amp Code, Hermes Agent, OpenCode, and Vercel's fx ([Google AI](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)).
* **API Architectural Updates**: Released updates for the Gemini API introducing support for mid-conversation instruction injections ([Google AI](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)) and Tool Retrieval ([Google AI](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/)).
* **Search & Vision Capabilities**: Rolled out *Nano Banana 3*, an image model integrated into Google Search supporting step-by-step canvas editing and transparent backgrounds ([Google AI](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/)), alongside Search Live visual outputs for voice flows ([Google AI](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/)).

---

### Hugging Face

* **Data Engineering & Storage**: Highlighted petabyte-scale streaming data movement directly from Amazon S3 into Hugging Face Buckets via the `hf-s3ream` pipeline ([Hugging Face](https://huggingface.co/blog/hf-s3ream)).
* **Model Releases & Architecture**:
  * **Mistral Large 4**: Released under the moniker "Le Chonk" on the Hub ([Hugging Face](https://huggingface.co/blog/mistral-large4)).
  * **Liquid AI (LFM3 / LFM2.5-24B-A2B)**: Added specialized multimodal models and high-efficiency on-device agent variants ([Hugging Face](https://huggingface.co/blog/LiquidAI/lfm3), [Hugging Face](https://huggingface.co/blog/LiquidAI/lfm25-24b-a2b)).
  * **Meta Muse Spark Open**: Introduced Meta's open-weight frontier multimodal Mixture-of-Experts model ([Hugging Face](https://huggingface.co/blog/meta-muse-spark-open)).
  * **IBM Granite Docs & SLMs**: Released *Granite Docling V2* vision-language models for document conversion ([Hugging Face](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models)) and integrated the LLM-native markup language *LLMON* into Granite 4.1 ([Hugging Face](https://huggingface.co/blog/ibm-granite/llmon-an-llm-native-markup-language-now-in-granite)).
* **Inference & Hardware Optimization**:
  * Published optimization benchmarks for MoE expert streaming allowing 180B parameter models to run within 32GB RAM constraints ([Hugging Face](https://moe-expert-streaming)).
  * Detailed system-level profiling and native model execution pipelines across AWS Trainium (TorchNeuronX) ([Hugging Face](https://huggingface.co/blog/torch-neuronx-model-support)) and Google Cloud TPUs (`hf-torchtpu`) ([Hugging Face](https://huggingface.co/blog/hf-torchtpu)).
  * Released the `llama.cpp` benchmark dashboard optimized for AMD Ryzen and Radeon architectures ([Hugging Face](https://huggingface.co/blog/ggml-org/llamacpp-amd-bench)).
* **Agentic Frameworks & Verification**: Introduced *recall-eval* for testing agentic memory retrieval limits ([Hugging Face](https://huggingface.co/blog/recall-eval)), alongside Microsoft’s *ThinkingBox* framework which translates database evaluation feedback directly into Reinforcement Learning (RL) rewards for agents ([Hugging Face](https://huggingface.co/blog/microsoft/thinkingbox-training)).