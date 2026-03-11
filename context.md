# Project Context — AI Accelerator Architecture Analysis

## Overview
Multi-page HTML/CSS/JS website that provides real-time interactive simulations of four AI hardware architectures: GPU, TPU, NPU, and FPGA. Built for Advanced Computer Architecture course project.

## Tech Stack
- Pure HTML5, CSS3, JavaScript (no frameworks)
- Canvas API for all simulations
- No build tools required — open `index.html` directly

## File Structure
```
index.html       — Landing page with particle background, architecture cards (now 5 archs)
cpu.html         — CPU superscalar pipeline simulation
gpu.html         — GPU SIMT parallel architecture simulation
tpu.html         — TPU systolic array simulation
npu.html         — NPU neural processing unit simulation
fpga.html        — FPGA reconfigurable logic simulation
compare.html     — Side-by-side architecture comparison (5 archs)
css/style.css    — Shared futuristic dark theme styles
context.md       — This file (project context)
progress.md      — Progress tracking
COPILOT.md       — Development guidelines
```

## Architecture Simulations

### CPU (cpu.html)
- Visualizes multi-core superscalar pipeline (IF→ID→EX→MEM→WB)
- Instructions (ALU/FP/LD/BR) flow stage-by-stage; stall bubbles and branch misprediction flushes animated
- Cache hit/miss indicators per core (green dot = L1 hit, orange = miss)
- Controls: core count, IPC width, pipeline depth, clock speed, L1 cache size
- Metrics: GFLOPS, IPC achieved/peak, pipeline efficiency, branch prediction accuracy

### GPU (gpu.html)
- Visualizes Streaming Multiprocessors (SMs) with CUDA cores
- Data particles flow: Global Memory → L2 Cache → SMs → Output
- Controls: SM count, cores/SM, clock speed, memory bandwidth, batch size
- Metrics: TFLOPS, utilization %, latency, power

### TPU (tpu.html)
- Visualizes systolic array with MAC processing elements
- Diagonal wave propagation pattern for matrix multiply
- Controls: array dimension (N×N), precision (INT8/BF16/FP32), clock, HBM bandwidth, batch size
- Metrics: TOPS, MXU utilization, latency, power

### NPU (npu.html)
- Visualizes neural network layer pipeline with dedicated cores
- Data pulses flow through network layers with activation
- Controls: neural cores, MACs/core, layers, clock, SRAM size
- Metrics: TOPS, inferences/sec, latency, efficiency (TOPS/W)

### FPGA (fpga.html)
- Visualizes CLB grid with programmable routing
- Configuration animation when workload changes (CNN/RNN/Transformer)
- Controls: grid size, DSP blocks, workload type, clock, BRAM
- Metrics: GOPS, CLB utilization, latency, power

### Comparison (compare.html)
- Five mini simulations running simultaneously (CPU, GPU, TPU, NPU, FPGA)
- Workload selector: MatMul, CNN, Transformer, RNN
- Batch size selector affects all metrics
- Animated comparison bars for throughput, latency, efficiency, utilization
- CPU shown as baseline — performs worst on AI workloads to highlight why accelerators exist

## Controls (All Pages)
- **⏸ PAUSE / ▶ PLAY**: Freezes/resumes the simulation animation
- **↺ RESET**: Clears all state, resets sliders to defaults, restarts simulation

## Design
- Dark futuristic theme (#060614 background)
- Color coding: GPU=cyan, TPU=magenta, NPU=green, FPGA=purple
- Grid pattern background, glassmorphism cards
- All simulations are data-driven — changing parameters updates visualization in real-time
