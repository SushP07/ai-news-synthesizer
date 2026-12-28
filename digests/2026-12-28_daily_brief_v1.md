# Daily AI Research Digest
*Generated on: December 28, 2026 at 15:32*

Here is the high-signal technical digest, filtered and structured by source channel:

### **OpenAI**
* **Inference Optimization on Custom Silicon:** OpenAI optimized model inference kernels on Etched architecture, engineering a custom Kimi-K3 kernel in 28 hours that achieves 97% of its theoretical performance ceiling [Etched Integration](https://openai.com/index/faster-inference-with-etched).
* **Automated Kernel & Vulnerability Pipelines:** Deployed automated agent pipelines utilizing GPT-6 Cyber and Codex frameworks to scan, validate, and patch 948 local privilege-escalation vulnerabilities in the Linux kernel and 146 Firefox bugs [Linux Kernel Pipeline](https://openai.com/index/a-thousand-fewer-paths-to-root) | [Mozilla Security](https://openai.com/business/customer-stories/mozilla-firefox-security).
* **Architectural Upgrades & Tooling:** Released the GPT-6 model tier alongside *Intelligent UI* (utilizing a server-side compiler, client runtime, and platform-native renderers) and introduced *dots*, a persistent proactive agent runtime across clients [Intelligent UI](https://openai.com/index/how-we-built-intelligent-ui) | [Introducing Dots](https://openai.com/index/introducing-dots).
* **Model Releases:** Introduced GPT-6.3 Astra (flagship model for complex reasoning), GPT-6.1 Sol (cost-efficient agentic variant priced at 20% of Astra tokens), and GPT-Live-1.2 with full-duplex video and audio interaction [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra) | [GPT-6.1 Sol](https://openai.com/index/introducing-gpt-6-1-sol) | [GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2).

---

### **Google AI**
* **Frontend and Mobile Infrastructure:** Released the Google Finance native iOS application integrating real-time market portfolios with instant Gemini insights [Google Finance iOS](https://blog.google/products-and-platforms/products/search/google-finance-ios-app/).
* **Model and API Extensions:** Introduced mid-conversation instruction updates for the Gemini API alongside the *Verify AI API* expansion utilizing SynthID Detector and C2PA Content Credentials [Gemini API Updates](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) | [SynthID Detector](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/).
* **Agent Integration:** Announced Google AI Ultra plan compatibility across third-party coding agents including Amp Code, Hermes Agent, and OpenCode [Google AI Ultra Coding Agents](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/).

---

### **Hugging Face**
* **Library & Tokenizer Releases:** Published `tokenizers v1.0.0` focused on runtime performance improvements and correctness [Tokenizers v1.0.0](https://huggingface.co/blog/tokenizers-v1-release).
* **Quantization & Efficiency:** Released LFM3-DFlash2 drafters achieving up to 4.5x faster inference speeds for LiquidAI LFM3 models on edge and mobile hardware [LFM3 DFlash2](https://huggingface.co/blog/LiquidAI/lfm3-dflash2).
* **Multi-Agent Systems & Training:** Open-sourced `ThinkingBox`, a reinforcement learning framework turning database verification failures directly into RL post-training rewards for agents [ThinkingBox](https://huggingface.co/blog/microsoft/thinkingbox-training).
* **Hardware Interoperability:** Added native `TorchNeuron` integrations for high-performance model deployments across AWS Trainium infrastructure [TorchNeuron Support](https://huggingface.co/blog/hf-torchneuron).