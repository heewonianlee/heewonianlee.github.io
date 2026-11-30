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

Each MAC lane in Conv Block 3 needs 9 INT8 weights to compute a 3 × 3 convolution in parallel. Storing each tap in a separate bank required nine logical weight banks (BRAMs) per lane.

### How

I packed the nine weights for each into one 72-bit word (9 × 8 bits). A single read supplies all nine taps to one lane. I used `ARRAY_PARTITION` along the lane dimension so that all active lanes can read their own words concurrently, using on-chip LUTRAM or BRAM.

### Result

| Layer | Active MAC lanes | Logical weight banks before packing | Logical weight banks after packing |
| --- | ---: | ---: | ---: |
| `Conv3_1` | 16 | 144 | 16 |
| `Conv3_2` | 32 | 288 | 32 |

It is also logically correct, because logical weight banks after packing is 9 times smaller than the original one.

## 4. Arithmetic & Bit-Width Optimization

### Why

An INT8 activation and an INT8 weight can produce a product that exceeds the INT8 range. So I chose the width of each arithmetic stage separately, so that each data could perfectly fit into.

### How

I used signed `ap_int` types for the intermediate values and explicitly mapped selected multiplications to DSPs. The table follows one convolution datapath.

| Stage | Width | Operation |
| --- | ---: | --- |
| Product | 16 bits | Multiply an INT8 activation by an INT8 weight. |
| Partial sum | 19 bits | Accumulate products within a group. |
| Reduction | 23 bits | Combine the partial sums. |

### Result

In the November 12 HLS comparison for `conv_block3_reuse`, the narrower intermediates reduced estimated LUT and FF use. Estimated block latency stayed at **2.603 ms**, and DSP use increased.

| Block 3 HLS estimate | Before narrowing | After narrowing | Change |
| --- | ---: | ---: | ---: |
| Latency | 2.603 ms | 2.603 ms | 0.000 ms |
| LUT | 81,390 | 77,071 | −5.3% |
| FF | 57,337 | 53,117 | −7.4% |
| DSP | 231 | 255 | +10.4% |

Actually it was different from what I expected, because DSP use had increased. I guess it's because I used several data size that is not power of 2, so the compiler generated unnecessary structures to match this bits architectures. 

## 5. Trivial Techniques 

### Supporting Implementation

I reduced the configured stream FIFO depth from 64 to 16 entries. The sequential parameter loader targets an initiation interval of one cycle with `PIPELINE II=1`.

### Current Bottleneck 

In the 100 MHz Vivado RTL simulation, that preload took **3.434 ms of the 5.969 ms inference (57.5%)**. It exceeded the HLS load estimate of 0.763 ms by 2.671 ms, accounting for about 89% of the total estimation gap. The transfer path is the first place I would look to reduce frame latency.

### DSP Packing

Our DSP is 32 bits based. When we calculate 8 × 8 bits multiplications, only lower 16 bits are used and upper 16 bits are remaining unused, which is inefficient. I found a reference from AMD doing two multiplications at the same time inside a single DSP. I'm not sure if I can implement it on HLS, it could be future work.

[Accelerator implementation and timing breakdown on GitHub](https://github.com/heewonianlee/cnn-hls-accelerator)
