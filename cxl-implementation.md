---
layout: default
title: CXL-SSD Cache Implementation
permalink: /projects/cxl-cache/implementation/
---

[← CXL-SSD capstone]({% link cxl-cache.md %})

# Implementation

## How an application request reaches the device

Viper and YCSB ran in a Linux guest under gem5. When an application accessed a mapped address, the simulated system translated the virtual address to a physical address. The physical address range determined whether the request went to local DRAM or through the CXL.mem path. Our experiments focused on requests routed to the CXL-attached SSD.

![Figure 1. Address translation routes a load or store to local DRAM or to the CXL memory device.]({{ '/assets/cxl/memory-request-path.png' | relative_url }})

*Figure 1. Memory request routing in the full-system simulator (capstone paper, p. 3).*

## What changes inside the CXL-SSD

On the cached path, the device checks its DRAM cache before accessing SimpleSSD. A hit can be served from DRAM. On a miss, the miss status handling register (MSHR) tracks outstanding requests to the backend. The diagram also shows the direct path used to bypass the cache.

![Figure 2. The device can route a request through the DRAM cache and MSHR or directly to the SimpleSSD interface.]({{ '/assets/cxl/cache-backend-path.png' | relative_url }})

*Figure 2. Cached and direct paths to the SSD backend (capstone paper, p. 3).*

We varied the amount of data managed by **one DRAM cache entry** from 64 B to 16 KB while keeping the **SSD backend page** at 4 KB. For example, a 64 B entry lets the cache track neighboring parts of the same SSD page independently. A 16 KB entry groups four backend pages under one cache entry. We compared throughput across these settings to see when nearby data was reused enough to justify a larger entry.

[Read the original figures and method in the capstone paper (PDF, p. 3)]({{ '/assets/cxl/capstone-paper.pdf' | relative_url }}#page=3)
