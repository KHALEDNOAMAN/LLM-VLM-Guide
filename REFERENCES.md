# References

This project separates **stable research ideas** from the **fast-changing model landscape**.

For a historical or architectural claim, prefer the original paper. For a current model capability or active model name, prefer the provider's official documentation.

## Core research papers

**[1] Vaswani et al. (2017) — Attention Is All You Need**  
The original Transformer paper. Introduces the encoder-decoder Transformer based on scaled dot-product attention and multi-head attention, and discusses the parallelization advantages of the approach.

- arXiv: https://arxiv.org/abs/1706.03762
- NeurIPS: https://papers.nips.cc/paper/7181-attention-is-all-you-need

**[2] Devlin et al. (2018) — BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding**  
A foundational encoder-only Transformer pretraining paper.

- arXiv: https://arxiv.org/abs/1810.04805

**[3] Brown et al. (2020) — Language Models are Few-Shot Learners**  
The GPT-3 paper. Important for understanding large-scale autoregressive language modeling and the emergence of broad few-shot behavior at scale.

- arXiv: https://arxiv.org/abs/2005.14165
- OpenAI: https://openai.com/index/language-models-are-few-shot-learners/

**[4] Raffel et al. (2020) — Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer**  
The T5 paper. Important for the encoder-decoder and text-to-text framing.

- arXiv: https://arxiv.org/abs/1910.10683

**[5] Lewis et al. (2019) — BART: Denoising Sequence-to-Sequence Pre-training for Natural Language Generation, Translation, and Comprehension**  
Useful for understanding encoder-decoder pretraining and denoising objectives.

- arXiv: https://arxiv.org/abs/1910.13461

**[6] Radford et al. (2021) — Learning Transferable Visual Models From Natural Language Supervision**  
The CLIP paper. A landmark image-text representation-learning approach using large-scale image-text pairs.

- arXiv: https://arxiv.org/abs/2103.00020
- OpenAI implementation: https://github.com/openai/CLIP

**[7] Alayrac et al. (2022) — Flamingo: a Visual Language Model for Few-Shot Learning**  
An influential VLM architecture paper describing a bridge between pretrained vision and language components and support for interleaved visual/text sequences, including image and video input.

- arXiv: https://arxiv.org/abs/2204.14198

**[8] Liu et al. (2023) — Visual Instruction Tuning**  
The LLaVA paper. A representative vision-encoder + LLM connection with visual instruction tuning.

- arXiv: https://arxiv.org/abs/2304.08485
- Project: https://github.com/haotian-liu/LLaVA

**[9] Radford et al. (2022) — Robust Speech Recognition via Large-Scale Weak Supervision**  
The Whisper paper. Important for large-scale multilingual speech recognition.

- arXiv: https://arxiv.org/abs/2212.04356
- OpenAI overview: https://openai.com/index/whisper/
- Repository: https://github.com/openai/whisper

**[10] Dosovitskiy et al. (2020) — An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale**  
The Vision Transformer (ViT) paper. Important for understanding Transformer-style image encoding.

- arXiv: https://arxiv.org/abs/2010.11929

**[11] Fedus, Zoph & Shazeer (2021) — Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity**  
A landmark Mixture-of-Experts paper.

- arXiv: https://arxiv.org/abs/2101.03961

**[12] Gu & Dao (2023) — Mamba: Linear-Time Sequence Modeling with Selective State Spaces**  
A prominent selective state-space approach to sequence modeling.

- arXiv: https://arxiv.org/abs/2312.00752

**[13] Touvron et al. (2023) — LLaMA: Open and Efficient Foundation Language Models**  
Foundational research paper for the Llama family.

- arXiv: https://arxiv.org/abs/2302.13971

## Current official model documentation

These sources are intentionally listed separately because model names and capabilities change quickly.

**[14] Meta — Llama**  
Official Llama resources and current model information.

- https://ai.meta.com/llama/
- https://ai.meta.com/llama/get-started/

**[15] OpenAI — Models**  
Official current model catalog, capabilities and model IDs.

- https://developers.openai.com/api/docs/models
- https://developers.openai.com/api/docs/models/all

**[16] Anthropic — Claude models**  
Official current Claude model overview, capabilities, versioning and lifecycle information.

- https://platform.claude.com/docs/en/models/overview

**[17] Google DeepMind / Gemini**  
Official Gemini model and multimodal capability information.

- https://deepmind.google/models/gemini/
- https://ai.google.dev/gemini-api/docs/models

**[18] Meta — Llama 4**  
Current official documentation explicitly describing Llama 4 Scout and Maverick as natively multimodal models.

- https://ai.meta.com/llama/get-started/

**[19] Qwen — current multimodal families**  
Official Qwen repositories for Qwen3-VL and Qwen3-Omni.

- https://github.com/QwenLM/Qwen3-VL
- https://github.com/QwenLM/Qwen3-Omni

**[20] Mistral AI — Models**  
Current official catalog covering generalist, multimodal and specialized model offerings.

- https://docs.mistral.ai/models

**[21] DeepSeek — API model documentation**  
Official current model list and API model documentation.

- https://api-docs.deepseek.com/api/list-models/
- https://api-docs.deepseek.com/quick_start/pricing/

## Citation notes

- Bracketed references such as `[1]` in the README point to this file.
- A citation supports the specific historical or architectural claim around it; it does not mean the cited source endorses every simplification used for beginners in this guide.
- Current provider documentation is used for active model-family capabilities because those details change faster than research papers.
- The project intentionally avoids a fixed "best model" ranking. Capability is task-dependent, benchmark-dependent and often changes with the current model release.
