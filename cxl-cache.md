---
layout: default
title: DRAM Cache Granularity for CXL-Attached SSDs
permalink: /projects/cxl-cache/
---

[← All projects]({{ '/' | relative_url }}#selected-projects)

# DRAM Cache Granularity for CXL-Attached SSDs

Dowon Kim and Heewon Lee · Yonsei University  
Advised by Professor Won Woo Ro

[Capstone paper (PDF, 13 pages)]({{ '/assets/cxl/capstone-paper.pdf' | relative_url }})

## Summary

We kept the SSD page size fixed at 4 KB and varied the cache entry size from 64 B to 16 KB. I worked through the full research process, from reviewing prior work and framing the question to running full-system simulations, analyzing Viper and YCSB workloads, writing the paper, and presenting our findings.

## Reference

Wang et al., *A Full-System Simulation Framework for CXL-Based SSD Memory System* (2025), provided our baseline. Their gem5- and SimpleSSD-based simulator uses a DRAM cache with 4 KB entries. We used its 4 KB FIFO configuration as the comparison point for Viper.

## [Implementation]({% link cxl-implementation.md %})

Follow a memory request from the application to the SSD and see where we varied the DRAM cache entry size.

## Result

| Viper operation | Best entry size tested | Throughput gain over 4 KB FIFO |
| --- | ---: | ---: |
| Get | 64 B | +26.4% |
| Update | 64 B | +26.1% |
| Delete | 64 B | +11.8% |
| Insert | 16 KB | +11.5% |

YCSB showed why the choice also depends on cache coverage. Larger entries benefited workloads with spatial locality, but their throughput advantage became less consistent as the cache covered a smaller share of the working set.
