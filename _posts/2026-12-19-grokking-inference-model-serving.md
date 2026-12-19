---
title: "Grokking Inference: Model Serving"
description: "Tying the stack together with continuous batching, speculative decoding, and ML compilers."
permalink: /blog/grokking-inference-model-serving/
series: "Grokking Inference"
part: 5
date: 2026-10-09
hide_date: false
tags: [grokking-inference, llm-inference, compilers]
---

This post is about the layer that ties an LLM serving stack together into an actual engine: how requests get scheduled, how generation itself gets accelerated, and how the whole thing gets compiled down to fast GPU code.

## Batching: static vs. continuous

Running one request at a time on a GPU wastes almost all of its compute, so servers batch multiple requests together. The naive approach, **static batching**, groups a fixed set of requests, runs them together, and only starts a new batch once every request in the group has finished. The problem: requests finish at wildly different times (a 50-token reply and a 900-token reply don't end together), so short requests sit idle waiting for the slowest one in their batch to finish.

**Continuous batching** (introduced by the Orca paper, and sometimes called in-flight batching) fixes this by scheduling at the level of individual generation steps instead of whole requests. After every forward pass, finished requests leave the batch immediately and queued requests take the freed slot. The batch never fully drains. This single change is responsible for some of the largest throughput gains in modern serving engines like vLLM and SGLang, and it's effectively mandatory once you've adopted PagedAttention, since both are about packing more concurrent work into the same GPU memory.

<figure class="diagram" markdown="0">
<svg viewBox="0 0 640 202" role="img" aria-labelledby="diag-batch-title">
  <title id="diag-batch-title">Static batching leaves finished request slots idle until the longest request completes, whereas continuous batching fills freed slots immediately</title>
  <rect x="10" y="10" width="620" height="84" rx="8" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="26" y="30" font-size="10.5" font-weight="600" letter-spacing="0.06em" fill="var(--muted)">STATIC BATCHING</text>
  <rect x="26" y="39" width="210" height="20" rx="4" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.2"/>
  <text x="131" y="53" text-anchor="middle" font-size="11" font-weight="500" fill="var(--fg)">Req A</text>
  <rect x="240" y="39" width="320" height="20" rx="4" fill="none" stroke="var(--faint)" stroke-width="1.2" stroke-dasharray="4 3"/>
  <text x="400" y="53" text-anchor="middle" font-size="10.5" fill="var(--muted)">done, waiting for Req B</text>
  <rect x="26" y="64" width="534" height="20" rx="4" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.2"/>
  <text x="293" y="78" text-anchor="middle" font-size="11" font-weight="500" fill="var(--fg)">Req B (still running)</text>
  <line x1="564" y1="36" x2="564" y2="86" stroke="var(--muted)" stroke-width="1" stroke-dasharray="2 2"/>
  <text x="594" y="60" text-anchor="middle" font-size="9.5" fill="var(--muted)">next</text>
  <text x="594" y="71" text-anchor="middle" font-size="9.5" fill="var(--muted)">batch</text>
  <rect x="10" y="108" width="620" height="84" rx="8" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="26" y="128" font-size="10.5" font-weight="600" letter-spacing="0.06em" fill="var(--accent)">CONTINUOUS BATCHING</text>
  <rect x="26" y="137" width="210" height="20" rx="4" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.2"/>
  <text x="131" y="151" text-anchor="middle" font-size="11" font-weight="500" fill="var(--fg)">Req A (done)</text>
  <rect x="240" y="137" width="374" height="20" rx="4" fill="var(--code-bg)" stroke="var(--accent)" stroke-width="1.4"/>
  <text x="427" y="151" text-anchor="middle" font-size="11" font-weight="600" fill="var(--fg)">Req C joins immediately</text>
  <rect x="26" y="162" width="534" height="20" rx="4" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.2"/>
  <text x="293" y="176" text-anchor="middle" font-size="11" font-weight="500" fill="var(--fg)">Req B (uninterrupted)</text>
  <rect x="564" y="162" width="50" height="20" rx="4" fill="var(--code-bg)" stroke="var(--accent)" stroke-width="1.4"/>
  <text x="589" y="176" text-anchor="middle" font-size="10.5" font-weight="600" fill="var(--fg)">Req D</text>
</svg>
</figure>

## Speculative decoding

Decode generates one token per forward pass through the full model. It is memory-bandwidth-bound rather than compute-bound, meaning the GPU has spare compute capacity sitting idle during every decode step. Speculative decoding puts that idle compute to use: a small, fast **draft model** proposes several tokens ahead in a quick autoregressive burst, and the large **target model** then checks all of those proposed tokens in a single parallel forward pass, accepting the ones that match what it would have generated itself and discarding the rest from the first mismatch onward.

The appealing part is that this is *lossless*: the final output has exactly the same distribution as if the target model had generated every token itself, because mismatched tokens are always rejected and regenerated by the target model. The speedup comes entirely from how often the draft guesses correctly; a good draft/target pairing with a high acceptance rate can meaningfully cut the number of sequential target-model steps needed per response.

<figure class="diagram" markdown="0">
<svg viewBox="0 0 640 162" role="img" aria-labelledby="diag-spec-title">
  <title id="diag-spec-title">Speculative decoding flow where a draft model proposes k tokens and the target model verifies them in parallel</title>
  <defs>
    <marker id="arrow-spec" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="var(--muted)"/>
    </marker>
    <marker id="arrow-spec-accent" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="var(--accent)"/>
    </marker>
  </defs>
  <rect x="10" y="51" width="144" height="60" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="82" y="77" text-anchor="middle" font-size="12.5" font-weight="600" fill="var(--fg)">Draft model</text>
  <text x="82" y="94" text-anchor="middle" font-size="10.8" fill="var(--muted)">proposes k tokens</text>
  <line x1="154" y1="81" x2="188" y2="81" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-spec)"/>
  <rect x="192" y="45" width="160" height="72" rx="6" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="272" y="76" text-anchor="middle" font-size="12.5" font-weight="600" fill="var(--fg)">Target model</text>
  <text x="272" y="95" text-anchor="middle" font-size="10.8" fill="var(--muted)">verifies all k in parallel</text>
  <path d="M 352 70 C 388 70, 396 44, 434 44" fill="none" stroke="var(--accent)" stroke-width="1.4" marker-end="url(#arrow-spec-accent)"/>
  <text x="394" y="38" text-anchor="middle" font-size="10.2" font-weight="500" fill="var(--accent)">accepted</text>
  <path d="M 352 92 C 388 92, 396 118, 434 118" fill="none" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-spec)"/>
  <text x="394" y="135" text-anchor="middle" font-size="10.2" fill="var(--muted)">first mismatch</text>
  <rect x="438" y="18" width="192" height="52" rx="6" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.4"/>
  <text x="534" y="41" text-anchor="middle" font-size="12.5" font-weight="600" fill="var(--fg)">Keep tokens</text>
  <text x="534" y="57" text-anchor="middle" font-size="10.5" fill="var(--muted)">advance multiple steps</text>
  <rect x="438" y="92" width="192" height="52" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="534" y="115" text-anchor="middle" font-size="12.5" font-weight="600" fill="var(--fg)">Discard rest</text>
  <text x="534" y="131" text-anchor="middle" font-size="10.5" fill="var(--muted)">target generates token</text>
</svg>
</figure>

## ML compilers

Everything above assumes someone has already turned the model's math into fast GPU kernels. That's the compiler's job. Rather than running each operation (matrix multiply, layer norm, attention) as a separate kernel launch, inference compilers capture the model as a computation graph and apply optimizations like **operator fusion** (merging several small ops into one kernel to avoid repeated trips to GPU memory) and **kernel selection/autotuning** (picking or generating the fastest implementation for the exact shapes involved).

Different tools sit at different points on the spectrum: `torch.compile` traces and fuses PyTorch graphs just-in-time; XLA and TVM take a more general graph-IR approach usable across hardware backends; and TensorRT-LLM builds highly tuned, often hand-fused kernels specifically for NVIDIA GPUs, including fused attention and paged-KV-cache-aware kernels. Many engines also use CUDA graphs to capture a whole sequence of kernel launches once and replay it cheaply, cutting the per-step launch overhead that otherwise adds up across thousands of decode steps.

## Pulling it all together

A modern serving stack runs all of this at once: continuously batched requests, flowing through a disaggregated prefill/decode pipeline, using a quantized and attention-optimized model, with speculative decoding shaving off sequential steps, all compiled down to fused, autotuned kernels. No single trick gets you to production-grade serving alone; it's the composition of all these layers that does.

**Further reading:**
- Yu et al., *Orca: A Distributed Serving System for Transformer-Based Generative Models* (OSDI 2022)
- Leviathan et al., *Fast Inference from Transformers via Speculative Decoding*
- Bodo Engineering, *A Survey of AI Inference Compilers* (torch.compile, vLLM, XLA, TVM, TensorRT-LLM)
