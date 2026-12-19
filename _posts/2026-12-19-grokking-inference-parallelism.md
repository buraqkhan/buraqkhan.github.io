---
title: "Grokking Inference: Parallelism"
description: "Five ways to split a model across GPUs: data, tensor, pipeline, sequence, and expert parallelism."
permalink: /blog/grokking-inference-parallelism/
series: "Grokking Inference"
part: 2
date: 2026-10-23
hide_date: false
tags: [grokking-inference, llm-inference, parallelism]
---

A frontier model today can have hundreds of billions of parameters. No single GPU can hold that, let alone run it fast. So before a model ever answers a prompt, someone has had to decide how to carve it and the data flowing through it across a rack of GPUs. There isn't one way to do this; there are five, and real systems usually combine several at once.

## Data Parallelism (DP)

The simplest idea: copy the entire model onto every GPU, and give each copy a different slice of the batch to work on. Each replica computes independently and results (gradients during training, or just outputs during serving multiple replicas) are combined or kept separate. DP scales throughput almost linearly with GPU count, but it doesn't help at all if the model itself is too big to fit on one GPU in the first place; every replica still needs the full model in memory.

## Tensor Parallelism (TP)

When a single layer is too big, TP slices the weight matrices of that layer across GPUs, so each device computes a piece of the same matrix multiply and they combine results via collective communication (typically an all-reduce). This is **intra-layer** splitting, or "horizontal" cuts through one operation. It's extremely effective but chatty: because GPUs must sync after nearly every layer, TP is usually kept within a single node, over fast links like NVLink, rather than stretched across a network.

## Pipeline Parallelism (PP)

PP takes the opposite cut: instead of splitting one layer, it assigns *whole consecutive layers* to different GPUs, like stations on an assembly line. A batch is chopped into micro-batches that flow through the stages so no GPU sits fully idle while waiting on another. The trade-off is the "pipeline bubble": the startup and drain time where early or late stages have nothing to do. Schedulers try to minimize it with tricks like interleaved 1F1B scheduling.

## Sequence Parallelism (SP)

TP leaves certain operations, such as layer norm and dropout, replicated on every GPU because they're cheap to compute but expensive to store activations for. Sequence parallelism shards exactly those operations along the sequence-length dimension instead, so each GPU only holds activations for its slice of the sequence. It's usually paired with TP rather than used alone, trading a bit more communication for a meaningful cut in activation memory, which matters a lot for long-context models.

## Expert Parallelism (EP)

EP is specific to Mixture-of-Experts (MoE) models, where each layer contains many "expert" sub-networks but only routes each token to a handful of them. EP spreads the experts themselves across GPUs, and a router decides, per token, which GPU(s) it needs to visit. This keeps memory and compute proportional to the *active* experts rather than all of them; however, it introduces routing and load-balancing overhead, since some experts can get more traffic than others.

<figure class="diagram" markdown="0">
<svg viewBox="0 0 640 258" role="img" aria-labelledby="diag-par-title">
  <title id="diag-par-title">Five parallelism strategies: Data, Tensor, Pipeline, Sequence, and Expert Parallelism</title>
  <defs>
    <marker id="arrow-par" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="var(--muted)"/>
    </marker>
  </defs>
  <rect x="14" y="104" width="124" height="50" rx="6" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="76" y="134" text-anchor="middle" font-size="13" font-weight="600" fill="var(--fg)">Full model</text>
  <line x1="138" y1="129" x2="176" y2="129" stroke="var(--muted)" stroke-width="1.4"/>
  <line x1="176" y1="31" x2="176" y2="227" stroke="var(--muted)" stroke-width="1.4"/>
  <line x1="176" y1="31" x2="206" y2="31" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-par)"/>
  <line x1="176" y1="80" x2="206" y2="80" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-par)"/>
  <line x1="176" y1="129" x2="206" y2="129" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-par)"/>
  <line x1="176" y1="178" x2="206" y2="178" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-par)"/>
  <line x1="176" y1="227" x2="206" y2="227" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-par)"/>
  <rect x="210" y="12" width="416" height="38" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="228" y="36" font-size="12.5" font-weight="600" fill="var(--fg)">Data Parallelism</text>
  <text x="412" y="36" font-size="11.5" fill="var(--muted)">Replicate model, split the batch</text>
  <rect x="210" y="61" width="416" height="38" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="228" y="85" font-size="12.5" font-weight="600" fill="var(--fg)">Tensor Parallelism</text>
  <text x="412" y="85" font-size="11.5" fill="var(--muted)">Split weights within a layer</text>
  <rect x="210" y="110" width="416" height="38" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="228" y="134" font-size="12.5" font-weight="600" fill="var(--fg)">Pipeline Parallelism</text>
  <text x="412" y="134" font-size="11.5" fill="var(--muted)">Split layers across stages</text>
  <rect x="210" y="159" width="416" height="38" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="228" y="183" font-size="12.5" font-weight="600" fill="var(--fg)">Sequence Parallelism</text>
  <text x="412" y="183" font-size="11.5" fill="var(--muted)">Split activations by sequence</text>
  <rect x="210" y="208" width="416" height="38" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="228" y="232" font-size="12.5" font-weight="600" fill="var(--fg)">Expert Parallelism</text>
  <text x="412" y="232" font-size="11.5" fill="var(--muted)">Spread MoE experts across GPUs</text>
</svg>
</figure>

## Why you rarely pick just one

None of these are mutually exclusive; large deployments stack them. A typical trillion-parameter MoE setup might use TP within a node, PP across nodes, DP to scale out replicas, and EP to spread experts, all at the same time. The art of large-scale serving and training is mostly in choosing the right combination and sizes for each axis given your hardware's compute, memory, and network bandwidth.

**Further reading:**
- Shoeybi et al., *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism*
- Korthikanti et al., *Reducing Activation Recomputation in Large Transformer Models* (sequence parallelism)
- Fedus et al., *Switch Transformers* (expert parallelism origins)
