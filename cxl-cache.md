---
layout: default
title: Granularity-Aware DRAM Cache Design for CXL-SSD
permalink: /projects/cxl-cache/
---

[← All projects]({{ '/' | relative_url }}#selected-projects)

# Granularity-Aware DRAM Cache Design for CXL-SSD

Dowon Kim and Heewon Lee · Yonsei University  
Advised by Professor Won Woo Ro

[Capstone paper (PDF, 13 pages)]({{ '/assets/cxl/capstone-paper.pdf' | relative_url }})

## Summary

We wondered whether using a 4 KB DRAM cache entry to match the SSD’s 4 KB page size could waste cache space. If the CPU requests only 64 B and never accesses the rest of that page, the unused data still takes up space in the device’s DRAM cache.

We kept the SSD page size fixed at 4 KB and varied the cache entry size from 64 B to 16 KB. I worked through the full research process, from reviewing prior work and framing the question to running full-system simulations, analyzing Viper and YCSB workloads, writing the paper, and presenting our findings.

## Reference

Wang et al., *A Full-System Simulation Framework for CXL-Based SSD Memory System* (2025), provided our baseline. Their gem5- and SimpleSSD-based simulator uses a DRAM cache with 4 KB entries. We used its 4 KB FIFO configuration as the comparison point for Viper.

## Implementation

Viper and YCSB ran in a Linux under gem5. The physical address determined whether a request went to local DRAM or the CXL device (Figure 1). On the CXL-SSD's cached path, DRAM served cache hits and the miss status handling register tracked outstanding requests to the SSD backend (Figure 2).

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,200px),1fr));gap:1rem;max-width:540px;">
  <figure style="margin:0;">
    <a href="{{ '/assets/cxl/memory-request-path.png' | relative_url }}"><img src="{{ '/assets/cxl/memory-request-path.png' | relative_url }}" alt="A physical address selects local DRAM or the CXL device." style="display:block;width:100%;height:200px;object-fit:contain;cursor:zoom-in;"></a>
    <figcaption><small>Figure 1. Routing a memory request.</small></figcaption>
  </figure>
  <figure style="margin:0;">
    <a href="{{ '/assets/cxl/cache-backend-path.png' | relative_url }}"><img src="{{ '/assets/cxl/cache-backend-path.png' | relative_url }}" alt="The CXL-SSD serves a cache hit from DRAM and sends a miss to the SSD backend." style="display:block;width:100%;height:200px;object-fit:contain;cursor:zoom-in;"></a>
    <figcaption><small>Figure 2. Inside the CXL-SSD.</small></figcaption>
  </figure>
</div>

[Original figures in the capstone paper (p. 3)]({{ '/assets/cxl/capstone-paper.pdf' | relative_url }}#page=3)

We changed the size of the DRAM cache entry shown in Figure 2. For example, A 64 B entry lets the cache track parts of one 4 KB SSD page independently. A 16 KB entry groups four backend pages under one cache entry.

### Adaptive cache entry sizes

We also tested policies that select the DRAM cache entry size at runtime. We varied request sizes in YCSB and compared how the policies handled different access patterns.

| Policy | Workload | How it selects the entry size |
| --- | --- | --- |
| Frontier | Viper, YCSB | Uses the larger entry only when a write appears to extend the current write address frontier. In YCSB, we tested two size pairs: 2 KB / 8 KB and 4 KB / 16 KB. |
| Tri-modal | Viper | Selects among three entry sizes: 64 B, 4 KB, and 16 KB. |
| Random64-Seq4K | Viper | Uses the distance between request addresses to choose 64 B for random-like accesses and 4 KB for sequential-like accesses. |
| Read4K/Write16K | Viper | Uses 4 KB for reads and 16 KB for writes. |

## Result

| Viper operation | Best entry size tested | Throughput gain over 4 KB FIFO |
| --- | ---: | ---: |
| Get | 64 B | +26.4% |
| Update | 64 B | +26.1% |
| Delete | 64 B | +11.8% |
| Insert | 16 KB | +11.5% |

In Viper, fixed 4 KB entries were a useful baseline, but none of the four operations reached peak throughput at 4 KB. The trade-off was largest for Insert: the 64 B entries that worked best for Get, Update, and Delete cut Insert throughput by 91.7% relative to 4 KB FIFO.

[![Figure 12. Frontier gains 1.90% in mean YCSB throughput over fixed 4 KB and trails fixed 8 KB by 4.05%.]({{ '/assets/cxl/frontier-ycsb.png' | relative_url }})]({{ '/assets/cxl/frontier-ycsb.png' | relative_url }})

*Figure 12. YCSB throughput, variability, and loss for Frontier (4 KB + 16 KB), relative to fixed 4 KB and 8 KB entries.*

Our Frontier policy adapted the entry size to the write pattern. Across the tested YCSB workloads, it **reduced the worst observed throughput loss by 0.94 percentage points** and raised mean throughput by **1.90%** compared with fixed 4 KB. Fixed 8 KB still achieved higher mean throughput. The benefit of adaptation was a smaller downside when workload conditions changed.

[Worst-loss comparison (Table 10, p. 10)]({{ '/assets/cxl/capstone-paper.pdf' | relative_url }}#page=10) · [Original figure (p. 11)]({{ '/assets/cxl/capstone-paper.pdf' | relative_url }}#page=11)
