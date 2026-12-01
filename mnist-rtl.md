---
layout: default
title: A CNN Accelerator for MNIST Inference
permalink: /projects/mnist-rtl/
---

[← All projects]({{ '/' | relative_url }}#selected-projects)

# A CNN Accelerator for MNIST Inference


For Yonsei University's EEE3551 course, our three-person team built a Verilog CNN accelerator to classify 28 × 28 MNIST images. We agreed on a common input/output interface for the layer modules so we could develop each layer independently and then integrate them into the full accelerator.

I implemented the first convolutional layer (Conv1) and the fully connected (FC) layer. I also handled weight preprocessing and organized the data into memory banks to support parallel reads. For the FC layer, I packed 16 channel weights into each 128-bit word so a single read supplied all 16 channels.

The accelerator took **5,646 cycles (56.5 µs) per image**. Timing the full application revealed that loading data on the MicroBlaze dominated runtime. 

[Team Presentation]({{ '/assets/mnist/CNN_Accelerator.pdf' | relative_url }})
Gyumin Kim, Heewon Lee, and Jaewoo Shin · Team 3 · June 12, 2026

## How the layers share hardware

A top-level FSM runs Conv1, Conv2, max pooling, and the fully connected layer in sequence. Each stage controls its own pipeline and signals completion. Adjacent stages share BRAM, with the scheduler granting the active stage access to its address bus (slides 2–12).

| Stage | Design decision | Cycles per image |
| --- | --- | ---: |
| Conv1 | Eight filters share one 3 × 3 window. Each valid window produces one output for each of the eight channels. | 799 |
| Conv2 | Four output lanes each reduce 3 × 3 products across eight input channels. Four passes cover all 16 output channels. | 2,757 |
| Max pooling | A 2 × 2 pool reduces each of the 16 feature maps to 12 × 12. | 579 |
| Fully connected | Each 128-bit weight read feeds 16 channels at one spatial position. The layer produces ten logits. | 1,511 |
| **Total** | **PL compute (slide 38)** | **5,646** |

Conv2 accounts for about 49% of the accelerator cycles. Computing four output channels per pass lets the design reuse the same four pipelines across all 16 filters. A ring line buffer updates one column at a time and reuses the pixels shared by overlapping windows (slides 13–21).

## Feeding the parallel datapath

The MicroBlaze writes 32-bit words. Asymmetric BRAM ports let the accelerator read operands at the width each layer needs. Conv1 reads one nine-weight kernel through a 128-bit port. Conv2 reads 72 weights through a 1,024-bit port, with 576 bits carrying weights. For the FC layer, the team transposed the weight layout so each 128-bit word holds one weight from each of the 16 channels at the same time. This reduced the scheduled work per class from **2,304 cycles to 144** (slides 23–34).

## What limited end-to-end performance

The dataset and model occupied about 10 MB, compared with 607.5 KB of on-chip BRAM. The application staged data in DDR3 and copied it into the accelerator's BRAM. In the uncached run, the processor spent **104.769 s** loading data, while the accelerator spent **0.564 s** computing all 10,000 images (slides 36–39).

| Measurement | Result | Scope |
| --- | ---: | --- |
| PL inference | 56.5 µs/image | Accelerator cycles only |
| Application without data cache | 105.333 s | 10,000 images |
| Application with 32 KB data cache | 3.694 s | 10,000 images, averaging 0.369 ms/image |
| Verification | 10,000/10,000 correct | The team also reported zero mismatched logits against its reference. |

We verified there is no difference between using cache or not, before applying cache.
The cache change delivered a **28.5× end-to-end speedup**. Conv2 was the longest hardware stage, but the largest measured application gain came from the processor's data path.

## FPGA resources and power

Mapping more multiplications to DSP slices increased their use from 3 to 211. Vivado's total power estimate fell from **1.599 W to 1.482 W** (7.3%). Final utilization was **65% LUT, 33% FF, 71% BRAM, and 88% DSP** (slides 41–43).
