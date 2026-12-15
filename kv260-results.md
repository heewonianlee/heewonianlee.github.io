---
layout: default
title: Experimental Results for the Kria KV260 CNN
permalink: /projects/kv260/results/
---

[← KV260 project]({% link kv260.md %})

# Experimental Results

## Hardware validation

I ran the CNN on the Kria KV260 and read both output logits through the AXI interface. For the one sample tested, the board reproduced the CPU reference and Vivado simulation outputs exactly.

| Output | CPU reference | RTL simulation (AXI) | KV260 |
| --- | ---: | ---: | ---: |
| Logit 0 | −36 | −36 | −36 |
| Logit 1 | 222 | 222 | 222 |

## Simulation vs. hardware

**Board timings are provisional.** The accelerator runs at 100 MHz. I assumed the same frequency for the A53 timer when converting ticks to milliseconds. I still need to verify that timer frequency independently.

| Timing interval | A53 timer ticks | Latency |
| --- | ---: | ---: |
| Vivado RTL simulation, start to done | — | 5.96926 ms |
| KV260, start to done | 596,551 | 5.96551 ms |
| KV260, end to end | 674,004 | 6.74004 ms |

Under that assumption, the board completed inference **3.75 µs earlier** than the simulation predicted, a **0.063%** difference. The end-to-end interval also includes input generation and register setup, adding about 0.775 ms in this run.

## Performance comparison

| Implementation | Clock | Latency | FPS equivalent |
| --- | ---: | ---: | ---: |
| Reference CPU FP32 | — | 6.470 ms | 154.6 |
| Reference CPU INT8 | — | 6.380 ms | 156.7 |
| Reference DPU B4096 | 300 MHz | 0.876 ms | 1,141.6 |
| HLS estimate | 100 MHz | 2.963 ms | 337.5 |
| RTL DATAFLOW only | 100 MHz | 2.535 ms | 394.5 |
| Full RTL simulation | 100 MHz | 5.969 ms | 167.5 |
| KV260 accelerator | 100 MHz | 5.966 ms | 167.6 |
| KV260 end to end | 100 MHz | 6.740 ms | 148.4 |

The CPU and DPU figures come from the [reference paper]({% link kv260-reference.md %}). I calculated FPS as 1,000 divided by single-inference latency in milliseconds. Sustained throughput remains unmeasured.

**CPU comparison.** The provisional accelerator latency was 7.8% below the FP32 result and 6.5% below the INT8 result. Including setup put the total 5.6% above the INT8 result. The paper and my test may include different amounts of setup work.

**DPU comparison.** The accelerator took **6.81× as long** as the reference DPU. The simulated DATAFLOW pipeline used 253,502 cycles, close to the 262,800 cycles implied by the DPU's reported latency. That comparison excludes parameter loading on my design and ignores the DPU's 3× higher clock rate.

## Where the time went

| Stage | HLS estimate | Vivado RTL | Share of RTL time |
| --- | ---: | ---: | ---: |
| Weight and bias loading | 0.763 ms | 3.434 ms | 57.53% |
| DATAFLOW pipeline | 2.200 ms | 2.535 ms | 42.47% |
| **Total** | **2.963 ms** | **5.969 ms** | **100%** |

Loading weights and biases took **2.671 ms longer** in simulation than HLS predicted. That accounts for about **89%** of the gap between the estimate and the full RTL simulation.

## Next steps

I plan to verify the timer frequency, repeat the timing measurements across multiple inputs, and check each output against the CPU reference. Then I'll test whether keeping parameters on chip between inferences reduces latency and measure energy per inference.
