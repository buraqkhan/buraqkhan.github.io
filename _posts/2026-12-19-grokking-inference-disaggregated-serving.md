---
title: "Grokking Inference: Disaggregated Serving"
description: "Splitting prefill from decode onto dedicated GPU pools to keep TTFT and TPOT predictable."
permalink: /blog/grokking-inference-disaggregated-serving/
series: "Grokking Inference"
part: 1
date: 2026-08-10
hide_date: false
tags: [grokking-inference, llm-inference, serving]
---

Every time you send a prompt to an LLM, it secretly does two very different jobs back to back. The first job reads your entire prompt at once. The second job writes the answer one word at a time. For years serving engines ran both jobs on the same GPU, back to back, and it worked fine until it did not. This post is about why modern serving stacks are pulling these two jobs apart onto separate hardware, and what that buys you.

## The two phases of inference

**Prefill** is what happens the moment your prompt lands. The model runs a single forward pass over every token of the prompt at once, producing the first output token and, critically, populating the KV cache along the way. Because it chews through many tokens in parallel, prefill is **compute-bound**. It keeps the GPU's matrix-multiply units saturated and scales with raw FLOP throughput.

**Decode** is everything after that. The model emits one token, feeds it back in, emits the next, and repeats in a strictly sequential loop. Each step only has one new token's worth of math to do, but it still has to pull the entire model's weights and the ever-growing KV cache through GPU memory every single step. That makes decode **memory-bandwidth-bound** instead.

## Why the KV cache exists

Without caching, generating token 500 would mean re-attending to all 499 prior tokens from scratch every step. That would be wasteful and quadratic. The KV cache fixes this by storing each layer's key and value tensors the moment they're computed, so later decode steps just look them up instead of recomputing them. It's the model's short-term memory of the conversation so far, and it's often the single biggest consumer of GPU memory in production serving, bigger than the model weights themselves once contexts and batch sizes grow.

## Why mixing the two phases hurts

Classic serving engines batch prefill and decode together on the same GPUs. The trouble is that one incoming prompt's prefill can be heavy enough to stall every decode step already in flight, since the scheduler interleaves them on shared hardware. That shows up as two distinct latency numbers degrading together: **time-to-first-token (TTFT)**, prefill's job, and **time-per-output-token (TPOT)**, decode's job. Push harder on throughput and both start missing their targets at once.

## The fix: disaggregate

Systems like DistServe, Splitwise, and Mooncake converge on the same idea: give prefill and decode their own dedicated pools of GPUs. A prompt is processed on a "prefill worker," and the resulting KV cache is shipped over a fast interconnect to a separate "decode worker," which takes over generating the response.

<figure class="diagram" markdown="0">
<svg viewBox="0 0 640 120" role="img" aria-labelledby="diag-disagg-title">
  <title id="diag-disagg-title">Disaggregated serving flow from incoming prompt through prefill worker, KV cache transfer, and decode worker to streamed tokens</title>
  <defs>
    <marker id="arrow-disagg" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="var(--muted)"/>
    </marker>
    <marker id="arrow-disagg-accent" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="var(--accent)"/>
    </marker>
  </defs>
  <rect x="8" y="31" width="110" height="58" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="63" y="57" text-anchor="middle" font-size="12.5" font-weight="500" fill="var(--fg)">Incoming</text>
  <text x="63" y="73" text-anchor="middle" font-size="12.5" font-weight="500" fill="var(--fg)">prompt</text>
  <line x1="118" y1="60" x2="152" y2="60" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-disagg)"/>
  <rect x="156" y="23" width="136" height="74" rx="6" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="224" y="55" text-anchor="middle" font-size="13" font-weight="600" fill="var(--fg)">Prefill worker</text>
  <text x="224" y="74" text-anchor="middle" font-size="11" fill="var(--muted)">compute-bound</text>
  <line x1="292" y1="60" x2="368" y2="60" stroke="var(--accent)" stroke-width="1.5" marker-end="url(#arrow-disagg-accent)"/>
  <text x="331" y="45" text-anchor="middle" font-size="10.5" font-weight="500" fill="var(--accent)">KV cache</text>
  <text x="331" y="77" text-anchor="middle" font-size="10.5" fill="var(--muted)">transfer</text>
  <rect x="372" y="23" width="136" height="74" rx="6" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="440" y="55" text-anchor="middle" font-size="13" font-weight="600" fill="var(--fg)">Decode worker</text>
  <text x="440" y="74" text-anchor="middle" font-size="11" fill="var(--muted)">memory-bound</text>
  <line x1="508" y1="60" x2="538" y2="60" stroke="var(--muted)" stroke-width="1.4" marker-end="url(#arrow-disagg)"/>
  <rect x="542" y="31" width="90" height="58" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="587" y="57" text-anchor="middle" font-size="12" font-weight="500" fill="var(--fg)">Streamed</text>
  <text x="587" y="73" text-anchor="middle" font-size="12" font-weight="500" fill="var(--fg)">tokens</text>
</svg>
</figure>

This buys two things. Decode steps stop being randomly interrupted by someone else's prefill, so TPOT becomes far more predictable. Each pool can also be tuned independently. Prefill workers lean into parallelism and big batches, while decode workers are sized around memory bandwidth and KV cache capacity, rather than using one configuration that compromises for both jobs.

The cost is that the KV cache now has to cross the network between the two workers, so disaggregation only pays off when the interconnect (NVLink, InfiniBand) is fast relative to how much cache you're moving. It's also the reason projects like LMCache exist as a dedicated layer for offloading, transferring, and sharing KV caches across engines.

## The takeaway

Disaggregated serving is really an old systems idea applied to LLMs: when two workloads have fundamentally different resource profiles, don't force them to share infrastructure. Give each one hardware shaped for what it actually needs, and pay a small transfer cost to glue them back together.

**Further reading:**
- Zhong et al., *DistServe: Disaggregating Prefill and Decoding for Goodput-optimized LLM Serving* (arXiv:2401.09670)
- Patel et al., *Splitwise: Efficient Generative LLM Inference Using Phase Splitting*
- Qin et al., *Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving*
