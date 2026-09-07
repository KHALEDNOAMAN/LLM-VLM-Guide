# Architecture Matrix

This file is the compact reference sheet for the narrative in `README.md`.

The goal is not to rank models. It is to show what kind of thing each label describes and how information moves through the system.

## 1. Core architecture families

| Family | What enters | Main transformation | Typical output | Good mental model |
|---|---|---|---|---|
| Encoder-only | Text | Bidirectional contextual encoding | representations / task output | **Understand the input** |
| Decoder-only | Text | Causal self-attention + autoregressive generation | next tokens → text | **Continue the sequence** |
| Encoder-decoder | Source sequence | Encode source, then decode target | target sequence | **Read → transform → write** |
| Vision encoder | Image | Visual feature extraction | visual representation | **Turn pixels into features** |
| VLM | Image + text | Vision-language connection + language-side processing | text / other outputs | **Connect seeing with language** |
| Multimodal model | 2+ modalities | Modality-specific encoding + fusion | depends on model | **Combine several information types** |
| MoE | Usually tokens from a sequence | Router selects experts | transformed representations | **Use some parameters, not all** |
| State-space / hybrid | Sequence | State-space or mixed sequence processing | model-dependent | **Alternative sequence machinery** |

## 2. Classic Transformer shapes

```text
ENCODER-ONLY

input
  ↓
[Encoder blocks]
  ↓
contextual representation
```

```text
DECODER-ONLY

prompt
  ↓
[Decoder blocks]
  ↓
next-token distribution
  ↓
next token
  ↓
repeat
```

```text
ENCODER-DECODER

source
  ↓
[Encoder]
  ↓
encoded representation
  ↓
[Decoder] ← generated tokens
  ↓
target sequence
```

## 3. Common VLM patterns

```text
VISION ENCODER + PROJECTOR + LLM

image
 ↓
vision encoder
 ↓
visual features
 ↓
projector / adapter
 ↓
LLM
 ↓
answer
```

```text
CROSS-ATTENTION BRIDGE

visual features ─────────┐
                         ↓
                    cross-attention
                         ↑
language representations
```

```text
NATIVE / UNIFIED MULTIMODAL

text ───────┐
image ──────┼─→ multimodal processing → output
audio ──────┤
video ──────┘
```

These are conceptual patterns, not claims that every current model fits one box perfectly.

## 4. Input → output examples

| Task | Input | Typical internal path | Output |
|---|---|---|---|
| Text generation | text | tokenizer → embeddings → Transformer | text |
| Classification | text | tokenizer → encoder / model → head | label / score |
| Translation | text | encoder-decoder or suitable generation model | text |
| Image captioning | image | vision encoder → bridge → language model | text |
| Visual QA | image + text | visual encoding + fusion → generation | text |
| Speech recognition | audio | audio encoder / frontend → decoder | text |
| Video QA | video + text | visual + temporal representation → multimodal model | text |
| Omni-modal interaction | text/image/audio/video | multimodal encoding + fusion / unified architecture | text / speech / other outputs |

## 5. What each term answers

| Term | Question it answers |
|---|---|
| Transformer | **How is the neural computation organized?** |
| Language model | **What kind of sequence is being modeled?** |
| LLM | **Is this a large-scale language model?** |
| VLM | **Does the system connect vision and language?** |
| Multimodal model | **Can the model handle multiple modalities?** |
| Model family | **Which lineage / ecosystem does this model belong to?** |
| Product | **What user-facing system is built around the model?** |
