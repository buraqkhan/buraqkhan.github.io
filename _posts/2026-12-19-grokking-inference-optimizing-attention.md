---
title: "Grokking Inference: Optimizing Attention"
description: "Speeding up attention with grouped-query attention, FlashAttention, and PagedAttention."
permalink: /blog/grokking-inference-optimizing-attention/
series: "Grokking Inference"
part: 4
date: 2026-10-14
hide_date: false
tags: [grokking-inference, llm-inference, attention]
---

Attention is the mechanism that makes transformers work, and it's also the single most re-engineered part of the inference stack. There are two completely different kinds of optimization happening to it: ones that change the *math* (how many heads, how much they share), and ones that change the *systems* (how the computation and memory are organized on the GPU without changing the math at all). This post covers one of each pair.

## The math: from MHA to GQA

**Multi-Head Attention (MHA)** is the original design: every attention head gets its own query, key, and value projections. This gives maximum expressiveness, but it also means the KV cache has to store a full set of keys and values *per head*, which gets expensive fast as context length and batch size grow because decode is memory-bandwidth-bound. A bigger KV cache directly slows down generation.

**Grouped-Query Attention (GQA)** keeps the full set of query heads but shares key/value projections across groups of them. If you have 32 query heads split into 8 groups, each group of 4 query heads reads from just one shared key/value head, cutting the KV cache (and the memory traffic to read it) by 4x in this example, while every query head still computes its own attention weights. GQA sits deliberately between two extremes: MHA (one KV head per query head) and Multi-Query Attention, or MQA (a single KV head shared by *all* query heads, the most aggressive and most lossy option). Models like Llama 3 and Qwen3 use GQA precisely because it recovers most of MQA's speed with much less of its quality cost.

<figure class="diagram" markdown="0">
<svg viewBox="0 0 640 206" role="img" aria-labelledby="diag-gqa-title">
  <title id="diag-gqa-title">Comparison of Multi-Head Attention with one K/V head per query head versus Grouped-Query Attention with shared K/V heads</title>
  <rect x="10" y="10" width="298" height="186" rx="8" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25" stroke-dasharray="4 3"/>
  <text x="159" y="34" text-anchor="middle" font-size="11" font-weight="600" letter-spacing="0.06em" fill="var(--muted)">MULTI-HEAD ATTENTION</text>
  <line x1="94" y1="62" x2="184" y2="62" stroke="var(--muted)" stroke-width="1.4"/>
  <line x1="94" y1="98" x2="184" y2="98" stroke="var(--muted)" stroke-width="1.4"/>
  <line x1="94" y1="134" x2="184" y2="134" stroke="var(--muted)" stroke-width="1.4"/>
  <line x1="94" y1="170" x2="184" y2="170" stroke="var(--muted)" stroke-width="1.4"/>
  <circle cx="78" cy="62" r="16" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="78" y="66" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">Q1</text>
  <circle cx="78" cy="98" r="16" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="78" y="102" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">Q2</text>
  <circle cx="78" cy="134" r="16" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="78" y="138" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">Q3</text>
  <circle cx="78" cy="170" r="16" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="78" y="174" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">Q4</text>
  <rect x="184" y="49" width="76" height="26" rx="5" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="222" y="66" text-anchor="middle" font-size="11" font-weight="500" fill="var(--fg)">K/V 1</text>
  <rect x="184" y="85" width="76" height="26" rx="5" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="222" y="102" text-anchor="middle" font-size="11" font-weight="500" fill="var(--fg)">K/V 2</text>
  <rect x="184" y="121" width="76" height="26" rx="5" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="222" y="138" text-anchor="middle" font-size="11" font-weight="500" fill="var(--fg)">K/V 3</text>
  <rect x="184" y="157" width="76" height="26" rx="5" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="222" y="174" text-anchor="middle" font-size="11" font-weight="500" fill="var(--fg)">K/V 4</text>
  <rect x="332" y="10" width="298" height="186" rx="8" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25" stroke-dasharray="4 3"/>
  <text x="481" y="34" text-anchor="middle" font-size="11" font-weight="600" letter-spacing="0.06em" fill="var(--accent)">GROUPED-QUERY ATTENTION</text>
  <line x1="416" y1="62" x2="506" y2="80" stroke="var(--accent)" stroke-width="1.4"/>
  <line x1="416" y1="98" x2="506" y2="80" stroke="var(--accent)" stroke-width="1.4"/>
  <line x1="416" y1="134" x2="506" y2="152" stroke="var(--accent)" stroke-width="1.4"/>
  <line x1="416" y1="170" x2="506" y2="152" stroke="var(--accent)" stroke-width="1.4"/>
  <circle cx="400" cy="62" r="16" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="400" y="66" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">Q1</text>
  <circle cx="400" cy="98" r="16" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="400" y="102" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">Q2</text>
  <circle cx="400" cy="134" r="16" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="400" y="138" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">Q3</text>
  <circle cx="400" cy="170" r="16" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="400" y="174" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">Q4</text>
  <rect x="506" y="64" width="84" height="32" rx="5" fill="var(--code-bg)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="548" y="84" text-anchor="middle" font-size="11" font-weight="600" fill="var(--fg)">K/V 1–2</text>
  <rect x="506" y="136" width="84" height="32" rx="5" fill="var(--code-bg)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="548" y="156" text-anchor="middle" font-size="11" font-weight="600" fill="var(--fg)">K/V 3–4</text>
</svg>
</figure>

## The systems: FlashAttention and PagedAttention

These two don't change what attention computes. They change how it is executed and stored, which delivers a pure speed and memory win.

**FlashAttention** targets the *compute* step. The naive way to compute attention builds the full N×N score matrix in GPU high-bandwidth memory (HBM), which is slow to write and read back for large N. FlashAttention instead tiles the computation, processing blocks of queries and keys at a time, keeping intermediate results in the GPU's much faster on-chip SRAM, and never materializing the full matrix in HBM at all. It produces mathematically identical output to standard attention, just with far fewer memory round-trips, which is why it delivers large, exact speedups rather than an approximation.

**PagedAttention** targets the *storage* step, specifically the KV cache. Traditional serving pre-allocates one contiguous memory block per request, sized for the worst case, which wastes a lot of memory to fragmentation since most requests don't use their full allocation. PagedAttention borrows the idea of OS virtual memory paging: it carves the KV cache into fixed-size blocks that don't need to be contiguous in memory, and tracks which blocks belong to which request with a block table, just as an operating system maps virtual pages to physical ones. This is the core idea behind vLLM, and it's what lets serving engines pack far more concurrent requests into the same GPU memory.

<figure class="diagram" markdown="0">
<svg viewBox="0 0 640 186" role="img" aria-labelledby="diag-paged-title">
  <title id="diag-paged-title">PagedAttention mapping logical KV cache blocks from Request A and Request B into non-contiguous GPU memory slots via a block table</title>
  <defs>
    <marker id="arrow-paged" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="var(--muted)"/>
    </marker>
    <marker id="arrow-paged-accent" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="var(--accent)"/>
    </marker>
  </defs>
  <rect x="12" y="26" width="126" height="56" rx="6" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="75" y="51" text-anchor="middle" font-size="12.5" font-weight="600" fill="var(--fg)">Request A</text>
  <text x="75" y="67" text-anchor="middle" font-size="10.5" fill="var(--muted)">KV cache</text>
  <rect x="12" y="106" width="126" height="56" rx="6" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="75" y="131" text-anchor="middle" font-size="12.5" font-weight="600" fill="var(--fg)">Request B</text>
  <text x="75" y="147" text-anchor="middle" font-size="10.5" fill="var(--muted)">KV cache</text>
  <line x1="138" y1="45" x2="176" y2="38" stroke="var(--accent)" stroke-width="1.3" marker-end="url(#arrow-paged-accent)"/>
  <line x1="138" y1="63" x2="176" y2="70" stroke="var(--accent)" stroke-width="1.3" marker-end="url(#arrow-paged-accent)"/>
  <line x1="138" y1="125" x2="176" y2="118" stroke="var(--muted)" stroke-width="1.3" marker-end="url(#arrow-paged)"/>
  <line x1="138" y1="143" x2="176" y2="150" stroke="var(--muted)" stroke-width="1.3" marker-end="url(#arrow-paged)"/>
  <rect x="180" y="22" width="76" height="28" rx="5" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.4"/>
  <text x="218" y="40" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">Block A1</text>
  <rect x="180" y="56" width="76" height="28" rx="5" fill="var(--bg)" stroke="var(--accent)" stroke-width="1.4"/>
  <text x="218" y="74" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">Block A2</text>
  <rect x="180" y="102" width="76" height="28" rx="5" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="218" y="120" text-anchor="middle" font-size="11.5" font-weight="500" fill="var(--fg)">Block B1</text>
  <rect x="180" y="136" width="76" height="28" rx="5" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="218" y="154" text-anchor="middle" font-size="11.5" font-weight="500" fill="var(--fg)">Block B2</text>
  <rect x="336" y="14" width="292" height="158" rx="8" fill="var(--bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="482" y="37" text-anchor="middle" font-size="10.5" font-weight="600" letter-spacing="0.06em" fill="var(--muted)">NON-CONTIGUOUS GPU MEMORY</text>
  <rect x="354" y="52" width="60" height="40" rx="5" fill="var(--code-bg)" stroke="var(--accent)" stroke-width="1.4"/>
  <text x="384" y="76" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">A1</text>
  <rect x="422" y="52" width="60" height="40" rx="5" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="452" y="76" text-anchor="middle" font-size="11.5" font-weight="500" fill="var(--fg)">B2</text>
  <rect x="490" y="52" width="60" height="40" rx="5" fill="var(--bg)" stroke="var(--faint)" stroke-width="1" stroke-dasharray="3 3"/>
  <text x="520" y="76" text-anchor="middle" font-size="10.5" fill="var(--muted)">free</text>
  <rect x="558" y="52" width="54" height="40" rx="5" fill="var(--bg)" stroke="var(--faint)" stroke-width="1" stroke-dasharray="3 3"/>
  <text x="585" y="76" text-anchor="middle" font-size="10.5" fill="var(--muted)">free</text>
  <rect x="354" y="102" width="60" height="40" rx="5" fill="var(--code-bg)" stroke="var(--faint)" stroke-width="1.25"/>
  <text x="384" y="126" text-anchor="middle" font-size="11.5" font-weight="500" fill="var(--fg)">B1</text>
  <rect x="422" y="102" width="60" height="40" rx="5" fill="var(--bg)" stroke="var(--faint)" stroke-width="1" stroke-dasharray="3 3"/>
  <text x="452" y="126" text-anchor="middle" font-size="10.5" fill="var(--muted)">free</text>
  <rect x="490" y="102" width="60" height="40" rx="5" fill="var(--code-bg)" stroke="var(--accent)" stroke-width="1.4"/>
  <text x="520" y="126" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--fg)">A2</text>
  <rect x="558" y="102" width="54" height="40" rx="5" fill="var(--bg)" stroke="var(--faint)" stroke-width="1" stroke-dasharray="3 3"/>
  <text x="585" y="126" text-anchor="middle" font-size="10.5" fill="var(--muted)">free</text>
  <text x="482" y="159" text-anchor="middle" font-size="10.5" fill="var(--muted)">tracked by a block table</text>
  <path d="M 256 36 C 296 36, 314 72, 350 72" fill="none" stroke="var(--accent)" stroke-width="1.3" marker-end="url(#arrow-paged-accent)"/>
  <path d="M 256 70 C 310 70, 304 150, 520 150 L 520 145" fill="none" stroke="var(--accent)" stroke-width="1.2" stroke-dasharray="4 2" opacity="0.85" marker-end="url(#arrow-paged-accent)"/>
  <path d="M 256 116 C 298 116, 312 122, 350 122" fill="none" stroke="var(--muted)" stroke-width="1.3" marker-end="url(#arrow-paged)"/>
  <path d="M 256 150 C 304 150, 294 96, 452 96 L 452 95" fill="none" stroke="var(--muted)" stroke-width="1.2" stroke-dasharray="4 2" marker-end="url(#arrow-paged)"/>
  <text x="296" y="17" text-anchor="middle" font-size="10" fill="var(--muted)">block table</text>
</svg>
</figure>

## Why both matter together

A model with GQA still benefits from FlashAttention's fused kernels, and a serving engine using PagedAttention still needs an attention kernel that can efficiently read from its non-contiguous blocks. That is exactly why later FlashAttention versions had to be adapted to work with paged memory layouts. The math-side and systems-side optimizations aren't competing; they're stacked on top of each other in every serious serving engine today.

**Further reading:**
- Ainslie et al., *GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints* (arXiv:2305.13245)
- Dao et al., *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness*
- Kwon et al., *Efficient Memory Management for Large Language Model Serving with PagedAttention* (arXiv:2309.06180)
