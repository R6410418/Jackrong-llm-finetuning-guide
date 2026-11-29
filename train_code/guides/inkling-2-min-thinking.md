[Guide home](../../README.md) · [Training recipes](../README.md)

# Inkling_2_Min_Thinking

**Chain-of-thought distillation SFT · 4-bit QLoRA · Google Colab**

Adapt `Inkling-2-Mini` with reasoning trajectories produced by `DeepSeek-V4.1-Flash-1017`. The notebook uses Inkling's native message framing, trains only assistant thinking and final-answer tokens, and keeps every output on Google Drive so the Colab session can be resumed safely.

[Open in Colab](https://colab.research.google.com/github/R6410418/Jackrong-llm-finetuning-guide/blob/main/train_code/Inkling_2_Min_Thinking.ipynb) · [Notebook source](../Inkling_2_Min_Thinking.ipynb)

<p>
  <img src="../assets/inkling_2_min_thinking/model_hero_poster.png" width="760" alt="Inkling_2_Min_Thinking model hero poster">
</p>

## Before you run

Use an A100 or another GPU runtime with about 28 GB or more of CUDA VRAM. The notebook fixes tokenized examples and training at a 16,384-token limit. Store `WANDB_API_KEY` and `HF_TOKEN` in Colab Secrets only if you enable W&B logging or Hugging Face uploads.

The first code cell mounts Google Drive and creates `checkpoints/`, `lora/`, `processed_dataset/`, and `exports/` under the Drive run directory. Do not leave those artifacts only under Colab's ephemeral `/content` storage.

## Read the workflow

1. **Load Inkling in 4-bit.** Check the multimodal wrapper, tokenizer, physical loop depth, and effective context before preparing data.
2. **Normalize the reasoning records.** Stream ShareGPT-style conversations and extract strict `<think>...</think>` reasoning and final-answer fields.
3. **Filter with the native template.** Keep examples between 100 and 16,384 tokens after rendering Inkling's own chat template.
4. **Verify response-only masking.** Confirm system and user tokens are masked while assistant thinking and answer tokens remain trainable.
5. **Save the deliverables.** Persist checkpoints and the LoRA adapter to Drive, then optionally merge 16-bit weights or export GGUF.

## Field note

> **Validate one rendered row before training.** Re-tokenize the preview, reproduce its stored token count, and inspect the masked labels. A tokenization or response-boundary mismatch is cheaper to catch before a long Colab run.

## Artifacts and next steps

The notebook saves the LoRA adapter and tokenizer under `lora/` in Google Drive. Its final sections also provide controlled 16-bit and GGUF export paths; both uploads are disabled unless the corresponding configuration and Hugging Face token are supplied.
