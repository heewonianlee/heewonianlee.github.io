---
layout: default
title: KV260 CNN Optimizations
permalink: /projects/kv260/optimizations/
---

[← KV260 project]({% link kv260.md %})

# Core Optimization Techniques

## 1. Parallelism Tuning

### Why

Full channel-level parallelism in the deeper convolution layers consumed excessive FPGA resources to make full integration difficult.

### How

- I used two-lane processing (2 channels at the same time) in Conv Block 1 to increase parallelism.
- In Conv Block 3, I reused each set of MAC lanes across two phases. `Conv3_1` processed 32 input channels with 16 lanes per phase. `Conv3_2` processed 64 input channels with 32 lanes per phase.
- Within each lane, all 9 elements of the 3 × 3 kernel ran in parallel (loop unrolling).

### Result

HLS synthesis estimates for Conv Block 3:

| Metric | Full Parallel | Reuse16/32 | Change |
| --- | ---: | ---: | ---: |
| Latency | 1.730 ms | 2.603 ms | +50.5% |
| DSP | 449 | 255 | **−43.2%** |
| LUT | 94,423 | 77,071 | **−18.4%** |
| FF | 79,159 | 53,117 | **−32.9%** |
| BRAM_18K | 19 | 19 | No change |

## 2. Data Reuse & Streaming

### Why

Adjacent 3 × 3 convolution windows share input activations. Fetching all the elements again is inefficient. Between layers, I used a line buffer for data reuse.

### How

- **Within a layer**, When the window shifts right by one position, it retains two columns and takes in one new column (line buffer).
- **Between layers**, I connected stages with `hls::stream` FIFOs inside an HLS `DATAFLOW` region. Each stage can start once enough input arrives to produce its first output.

### Result

DDR memory access counts and the latency for fetching weights are reduced. The accelerator still reads the input features from DDR and writes the two final logits back to DDR.

## 3. Memory Architecture Optimization

### Why

Each active MAC lane in Conv Block 3 needs nine INT8 weights to compute a 3 × 3 convolution in parallel. Storing each tap in a separate bank required nine logical weight banks per lane.

### How

I packed the nine weights for each kernel into one 72-bit word (9 × 8 bits). A single read then supplies all nine taps to one lane. I used `ARRAY_PARTITION` along the lane dimension so all active lanes could read their own words concurrently. I used storage binding to map the on-chip arrays to LUTRAM or BRAM.

### Result

| Layer | Active MAC lanes | Logical weight banks before packing | Logical weight banks after packing |
| --- | ---: | ---: | ---: |
| `Conv3_1` | 16 | 144 | 16 |
| `Conv3_2` | 32 | 288 | 32 |

Both layers use one logical bank per lane while still supplying nine weights per lane per read.

## 4. Arithmetic & Bit-Width Optimization

I used INT8 weights and activations and explicitly mapped selected multiplications to DSPs. In one convolution datapath, an INT8 × INT8 multiply produces a 16-bit product. The partial sum uses 19 bits, and the reduction uses 23 bits. A layer-specific shift requantizes the result to INT8 for the next layer.

## Supporting implementation details

I reduced the configured stream FIFO depth from 64 to 16 entries and partitioned the bias and fully connected arrays to support their access patterns. The sequential parameter loader targets an initiation interval of one cycle with `PIPELINE II=1`.

## Current bottleneck: parameter loading

Before the DATAFLOW region starts, the accelerator copies weights and biases into internal arrays. In the 100 MHz Vivado RTL simulation, that preload took **3.434 ms of the 5.969 ms inference (57.5%)**. It exceeded the HLS load estimate of 0.763 ms by 2.671 ms, accounting for about 89% of the total estimation gap. The transfer path is the first place I would look to reduce frame latency.

## Early HLS study: MAC cascade and memory banking

In an earlier cascaded MAC design, I changed the bank count from six to eight to simplify bank indexing. HLS estimated **78 DSPs with six banks and 9 DSPs with eight banks**, with the same estimated latency of 4.354 ms in both configurations.

[Accelerator implementation and timing breakdown on GitHub](https://github.com/heewonianlee/cnn-hls-accelerator)
