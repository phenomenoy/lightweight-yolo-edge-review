# Lightweight YOLO for Resource-Constrained Multimedia Systems

**A Systematic Review of Compression, Deployment Failure Modes and Pipeline Co-Design**

Manuscript (in preparation / under review).

---

## What this review is about

Edge multimedia devices do not run object detection in isolation. A smart camera or a mobile analytics app runs the detector **beside** image-signal processing, a video codec, the display compositor and a radio — all sharing the same memory bandwidth and power budget.

In that setting, a lighter detector is only useful if its saved parameters and FLOPs actually turn into **lower end-to-end latency, less memory traffic and less power draw**. Many published compression results do not survive that translation. This review is organised around that gap.

## Contributions

1. **A PRISMA-adapted review protocol** over an **83-study corpus**, with explicit inclusion criteria (YOLO-based, at least one quantitative metric, deployment hardware stated).
2. **A seven-class taxonomy** organised by *intervention point* rather than by historical naming:

   | Class | Intervention point |
   |---|---|
   | I | Backbone reformulation |
   | II | Neck / feature-pyramid changes |
   | III | Attention and lightweight reweighting |
   | IV | Loss-function engineering (training-time only) |
   | V | Structured pruning and knowledge distillation |
   | VI | Quantisation |
   | VII | Hardware-aware neural architecture search |

3. **Deployment failure modes** that can erase an apparent compression gain — unsupported operators, dynamic memory access that blocks kernel fusion, INT8 calibration failure, accuracy collapse on small or domain-specific objects, and concurrent-workload interference.
4. **A multimedia pipeline view**: where detector inference competes with codec and display traffic on a shared LPDDR bus, and why standard kernels (depthwise, Ghost-style) are usually easier to deploy than dynamic attention.

## Practical recommendation

The most defensible workflow starts from the **target platform**, not from the newest YOLO release:

- sub-1 MB SRAM → depthwise separable convolution + pruning + quantisation-aware training
- shared LPDDR bottleneck → Ghost / ECA style ops + quantisation-aware training
- GPU-class edge → BiFPN, NMS-free variants
- mobile CPU / NPU → standard operators, ONNX path

and validate against a **concurrent codec workload** before reporting production FPS.

## Repository contents

```
manuscript/   the manuscript (docx + pdf)
figures/      figures from the manuscript (PRISMA flow, strategy comparison, pipeline diagram, decision workflow)
```

## Why I wrote this

My undergraduate work was on compressing a detector for privacy-region recognition. What surprised me was not that compression costs accuracy, but that *nobody could tell me beforehand how much* — the answer only came from running the full evaluation. This review was an attempt to find out whether the field already knows something about that question, and where it still does not.

## Note

Figures are exported from the manuscript. If you want to cite this work before publication, please contact the author.
