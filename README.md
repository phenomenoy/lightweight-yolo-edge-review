# Lightweight YOLO for Resource-Constrained Multimedia Systems

**Compression, Deployment Failure Modes and Pipeline Co-Design**

A structured narrative review by Xianshen Hu (Hunan University of Technology and Business). Manuscript prepared for submission to *Signal, Image and Video Processing* (Springer). Status: final manuscript ready, submission pending the publisher's submission system recovery. Not yet under review; no results are claimed beyond what the cited literature reports.

---

## Background and motivation

An edge camera may need to detect objects, encode video, and update a display within a single frame interval. On such devices the detector does not run alone: it shares memory bandwidth and power with the image signal processor, an H.264/H.265 codec, and the display compositor.

That changes what "lightweight" means. A detector with fewer parameters and FLOPs is only useful if the saving turns into lower end-to-end latency, less memory traffic, and stable frame rate **while the rest of the pipeline is running**. Published compression results are usually measured in isolation, so a gain on paper can disappear — or reverse — once an unsupported operator falls back to CPU, INT8 calibration fails on small objects, or the codec saturates the shared memory interface.

This review is organised around that gap: not another YOLO version history, but a deployment-centred account of where lightweighting works, where it silently fails, and how to test the difference.

## What the review does

1. **Seven-class taxonomy by intervention point** — backbone reformulation; neck/feature-pyramid changes; attention and lightweight reweighting; loss-function engineering; structured pruning and distillation; quantisation; hardware-aware architecture search. Organising by where the intervention happens, rather than by method name, makes strategies comparable across YOLO generations.
2. **Cross-application evidence synthesis** — reported results from agriculture, UAV, traffic, and industrial inspection, read alongside their deployment conditions instead of as bare accuracy numbers.
3. **Deployment failure-mode catalogue** — six failure modes (unsupported operators, kernel-fusion blockers, INT8 calibration failure, small-object accuracy collapse, concurrent-workload interference, temporal instability), each separated into reported observation, proposed mechanism, and a diagnostic test.
4. **Hardware-conditioned decision guide** — a selection procedure for five platform families (microcontroller, mobile CPU/NPU, Jetson-class GPU, desktop/edge server, FPGA), including a matched-comparison protocol: replay the same frames with and without the target codec workload before attributing any latency change to the detector.

## Method, stated plainly

This is a **structured narrative review**, not a systematic review. It provides representative coverage of 79 cited works and does not claim exhaustiveness; no complete screening log was kept, and no PRISMA flow numbers are reported. Figure 2's high/medium/low ratings are author synthesis against an FP32 YOLOv8n reference, not measurements, and are labelled as such in the text, caption, and limitations.

Claims about codec concurrency and viewing experience are presented as conditional engineering inferences or hypotheses to test, because direct YOLO-plus-codec experiments in the cited literature are scarce. The review says so where it matters.

## Materials

- `manuscript.tex` / `manuscript.pdf` — final two-column manuscript (10 pages including references), Springer Nature `sn-jnl` template
- `Fig1.pdf`–`Fig4.pdf` — taxonomy overview, rating matrix, pipeline diagram, platform selection branches
- 79 references, each verified against publisher records; DOIs given where verified

## Author

Xianshen Hu, Software Engineering, Hunan University of Technology and Business, Changsha, China. Research interests: efficient AI, model compression and quantisation, efficient LLM inference and deployment, data and annotation efficiency.
