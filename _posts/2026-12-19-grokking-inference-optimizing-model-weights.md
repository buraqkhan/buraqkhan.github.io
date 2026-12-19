---
title: "Grokking Inference: Optimizing Model Weights"
description: "Shrinking models with AWQ quantization, pruning, distillation, and KV cache offloading."
permalink: /blog/grokking-inference-optimizing-model-weights/
series: "Grokking Inference"
part: 3
date: 2026-09-20
hide_date: false
tags: [grokking-inference, llm-inference, quantization]
---

Splitting a model across more GPUs is one way to deal with its size. The other, complementary approach is to make the model itself smaller: fewer bits per weight, fewer weights, or fewer parameters altogether. This post covers the three classic ways to shrink a model: quantizing it, pruning it, and distilling it.

## Quantization

Model weights are normally stored as 16-bit floats. Quantization maps them down to lower-precision integers, such as INT8 or INT4. This cuts memory footprint and memory-bandwidth demand roughly in proportion to the bit-width reduction. The catch is that naive rounding degrades quality, because not every weight matters equally.

**AWQ** (Activation-aware Weight Quantization) is one of the more widely adopted answers to this. Its insight is that you shouldn't decide which weights are "salient" (too important to quantize harshly) by looking at the weights themselves. You should look at the *activations* that flow through them. A small fraction of weight channels (often under 1%) correspond to unusually large activation magnitudes, and protecting just those channels with a per-channel scaling factor dramatically reduces quantization error. The result is a model that can run in 3-4 bits with little quality loss, without needing any retraining or backpropagation, which is why it's been folded into vLLM, TensorRT-LLM, and Hugging Face Transformers, among others.

<figure class="diagram" markdown="0">
<svg viewBox="0 0 640 112" role="img" aria-labelledby="diag-awq-title">
  <title id="diag-awq-title">AWQ quantization pipeline from FP16 weights through salience detection, channel scaling, and INT4/INT3 quantization to a low-bit model</title>
  <defs>
    <marker id="arrow-awq" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="var(--muted)"/>
    </marker>
    <marker id="arrow-awq-accent" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="var(--accent)"/>
    </marker>
  </defs>
  <rect x="8" y="26" width="90" height="60" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="53" y="53" text-anchor="middle" font-size="12" font-weight="600" fill="var(--fg)">FP16</text>
  <text x="53" y="69" text-anchor="middle" font-size="11.5" fill="var(--muted)">weights</text>
  <line x1="98" y1="56" x2="119" y2="56" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-awq)"/>
  <rect x="123" y="22" width="124" height="68" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="185" y="48" text-anchor="middle" font-size="12" font-weight="600" fill="var(--fg)">Find salient</text>
  <text x="185" y="63" text-anchor="middle" font-size="12" font-weight="600" fill="var(--fg)">channels</text>
  <text x="185" y="79" text-anchor="middle" font-size="10.2" fill="var(--muted)">via activations</text>
  <line x1="247" y1="56" x2="268" y2="56" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-awq)"/>
  <rect x="272" y="26" width="110" height="60" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="327" y="53" text-anchor="middle" font-size="12" font-weight="600" fill="var(--fg)">Scale salient</text>
  <text x="327" y="69" text-anchor="middle" font-size="11.5" fill="var(--muted)">channels up</text>
  <line x1="382" y1="56" x2="403" y2="56" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-awq)"/>
  <rect x="407" y="26" width="104" height="60" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="459" y="53" text-anchor="middle" font-size="12" font-weight="600" fill="var(--fg)">Quantize to</text>
  <text x="459" y="69" text-anchor="middle" font-size="11.5" fill="var(--muted)">INT4 / INT3</text>
  <line x1="511" y1="56" x2="532" y2="56" stroke="var(--accent)" stroke-width="1.4" marker-end="url(#arrow-awq-accent)"/>
  <rect x="536" y="22" width="96" height="68" rx="6" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="584" y="48" text-anchor="middle" font-size="12" font-weight="600" fill="var(--fg)">Low-bit</text>
  <text x="584" y="63" text-anchor="middle" font-size="12" font-weight="600" fill="var(--fg)">model</text>
  <text x="584" y="79" text-anchor="middle" font-size="10" fill="var(--muted)">~same quality</text>
</svg>
</figure>

## A quick detour: KV cache efficiency

Alongside quantizing weights, production stacks also need to manage the **KV cache** efficiently: the per-request memory holding past attention keys and values across decode steps. This is where a project like **LMCache** fits in: it's not itself a weight-quantization technique, but a dedicated caching layer that moves KV cache off GPU memory, shares it across requests and even across separate inference engines, and supports the prefill/decode transfer that disaggregated serving depends on. It's worth knowing about alongside quantization because both are aimed at the same underlying constraint: GPU memory is scarce, and every byte you save (whether in the weights or in the cache) buys you a larger batch size.

## Pruning

Where quantization makes every weight cheaper, pruning simply removes some weights outright, setting them to zero. There are two flavors:

- **Unstructured pruning** zeroes out individual weights wherever they're least important, judged by magnitude or activation sensitivity. Methods like **SparseGPT** and **Wanda** can remove on the order of 50-60% of weights with minimal accuracy loss. However, the resulting sparsity pattern is irregular, so you need specialized sparse kernels to actually turn it into a speedup; otherwise the GPU still multiplies through the zeros.
- **Structured pruning** removes whole chunks at once, such as attention heads, layers, or hidden dimensions (as in LLM-Pruner or Sheared LLaMA). This is less surgical but translates directly into a smaller, denser model that runs faster on ordinary hardware with no special kernels required.

## Distillation

Distillation takes a different tack entirely: instead of editing an existing model's weights, you train a new, smaller "student" model to mimic the behavior of a larger "teacher." The student learns from the teacher's outputs (and sometimes its internal representations), effectively compressing what the teacher learned into a more compact architecture. This is how many of the small, fast models you can run locally today were made. They were never pretrained from scratch at that size; they were distilled down from something bigger.

## Putting them together

These three techniques aren't competitors; they stack. It's common to prune a model, quantize what's left, and distill a smaller model that's then itself quantized. Each technique attacks a different source of cost (bits per weight, number of weights, number of parameters), so combining them compounds the savings.

**Further reading:**
- Lin et al., *AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration* (arXiv:2306.00978)
- Frantar & Alistarh, *SparseGPT: Massive Language Models Can Be Accurately Pruned in One-Shot*
- Sun et al., *A Simple and Effective Pruning Approach for Large Language Models* (Wanda)
- Liu et al., *LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference* (arXiv:2510.09665)
