# 🧠 Monorepo: `cnn-from-scratch-to-hardware`
`cnn-from-scratch-to-hardware/`  
`├── README.md`  
`├── docs/`  
`├── phase0_math/`  
`├── phase1_numpy_cnn/`  
`├── phase2_cpu_cnn/`  
`├── phase3_graph_compiler/`  
`├── phase4_cuda_backend/`  
`├── phase5_lowering_codegen/`  
`├── phase6_os_runtime/`  
`├── phase7_real_compilers/`  
`└── phase8_ai_compiler/`

---

# 📘 ROOT README.md (bắt buộc)

Checklist:
-  Mục tiêu repo (learning OS + GPU + ML Systems)
-  Hardware đang dùng (CPU, GPU, RAM)
-  Toolchain (gcc, nvcc, Python, CUDA version)
-  Benchmark protocol
-  Link log profiling / report

---

# Phase 0 — Math & Conv Foundations

📁 `phase0_math/`
## Mục tiêu
- Hiểu CNN dưới dạng **linear algebra + data movement**
- Không code nhiều, nhưng **phải viết analysis**
---
## Cấu trúc
`phase0_math/`  
`├── conv_math.md`  
`├── flops_analysis.py`  
`├── memory_model.md`  
`└── arithmetic_intensity.ipynb`
## Checklist chi tiết
### conv_math.md
-  Conv2D definition (NCHW)
-  Padding / stride / dilation
-  Output shape formula
-  Ví dụ conv tay 3×3
### flops_analysis.py
-  Hàm tính FLOPs cho Conv2D
-  Test với VGG-like layer
-  In FLOPs / layer
### memory_model.md
-  Conv đọc bao nhiêu bytes?
-  Ghi bao nhiêu bytes?
-  im2col memory blow-up
### arithmetic_intensity.ipynb
-  Tính FLOPs / bytes
-  Vẽ biểu đồ AI
-  Nhận xét layer nào memory-bound
## Output mong đợi

> “Conv 3×3 small batch là memory-bound → cần fusion & tiling”
# Phase 1 — CNN from Scratch (NumPy)
📁 `phase1_numpy_cnn/`
## Mục tiêu
- Hiểu **training loop thật sự**
- Backprop không còn là magic
## Cấu trúc
`phase1_numpy_cnn/`  
`├── layers/`  
`│   ├── conv.py`  
`│   ├── relu.py`  
`│   ├── pool.py`  
`│   ├── linear.py`  
`│   └── softmax.py`  
`├── optim/`  
`│   └── sgd.py`  
`├── model.py`  
`├── train.py`  
`├── benchmark.py`  
`└── README.md`
## Checklist chi tiết
### layers/*
-  Conv2D forward (naive loop)
-  Conv2D backward (dW, dX)
-  ReLU forward/backward
-  MaxPool forward/backward
-  Linear forward/backward
### train.py
-  Training loop thuần NumPy
-  Loss giảm theo epoch
-  Accuracy MNIST ≥ 90%
### benchmark.py
-  Time từng layer
-  Print % time conv vs others
### README.md
-  Training curve
-  Bottleneck analysis
## Insight bắt buộc viết ra
- Conv chiếm >80% thời gian
- Pool gần như không đáng kể
- Python loop rất chậm → cần C/CUDA
# Phase 2 — CPU CNN (C / Cache / SIMD)

📁 `phase2_cpu_cnn/`
## Mục tiêu
- Hiểu **cache + memory hierarchy**
- Conv = cache locality problem
## Cấu trúc
`phase2_cpu_cnn/`  
`├── naive/`  
`│   └── conv_naive.c`  
`├── tiled/`  
`│   └── conv_tiled.c`  
`├── simd/`  
`│   └── conv_avx.c`  
`├── benchmark/`  
`│   └── benchmark.cpp`  
`├── Makefile`  
`└── README.md`
## Checklist chi tiết
### naive/conv_naive.c
-  Loop thứ tự cơ bản
-  Compile -O0, -O3
-  Measure runtime
### tiled/conv_tiled.c
-  Block theo H/W
-  Block theo IC/OC
-  Giảm cache miss
### simd/conv_avx.c
-  AVX2 intrinsic
-  Vectorize inner loop
-  So sánh auto-vectorization
### benchmark
-  Run trên input cố định
-  Lặp nhiều lần để ổn định
## README.md bắt buộc có
-  Bảng speedup
-  Phân tích cache
-  Tại sao SIMD nhanh

---
# # 🔥 Phase 3 — Graph IR & Mini Compiler

📁 `phase3_graph_compiler/`

---

## 🎯 Mục tiêu

- Chuyển từ “code CNN” → **graph + IR**
    
- Đây là bước chuyển quan trọng nhất
    

---

## 📁 Structure

phase3_graph_compiler/  
├── ir/  
│   ├── node.py  
│   ├── graph.py  
├── ops/  
├── passes/  
│   ├── fusion.py  
│   ├── dead_code.py  
│   ├── constant_fold.py  
├── visualize/  
├── examples/  
└── README.md

---

## ✅ Checklist

### IR

-  Node (op, inputs, attrs)
    
-  Graph class
    
-  Topological sort
    

---

### Graph builder

-  Define CNN graph manually
    
-  Serialize graph
    

---

### Passes

-  Dead node elimination
    
-  Constant folding
    
-  Conv + ReLU fusion
    

---

### Visualization

-  Print graph
    
-  Export DOT graph
    

---

## 📊 Deliverable

- Graph before/after optimization
    
- Op count reduction
    

---

## 🧠 Insight

> Model = graph → compiler transform graph

---

# Phase 4 — CUDA Backend

📁 `phase4_cuda_backend/`

---

## 🎯 Mục tiêu

- Hiểu GPU execution
    
- Chuẩn bị backend cho compiler
    

---

## 📁 Structure

phase4_cuda_backend/  
├── basic/  
├── conv_naive/  
├── conv_shared/  
├── conv_optimized/  
├── benchmark.cu  
└── README.md

---

## ✅ Checklist

-  Vector add
    
-  Matmul
    
-  Conv naive
    
-  Shared memory tiling
    
-  Loop unrolling
    

---

## 📊 Deliverable

- GPU benchmark
    
- Occupancy report
    

---

## 🧠 Insight

> GPU performance = memory + parallelism + occupancy

---

# 🔥 Phase 5 — Lowering & Codegen

📁 `phase5_lowering_codegen/`

---

## 🎯 Mục tiêu

- Build **mini compiler pipeline**
    

---

## 📁 Structure

phase5_lowering_codegen/  
├── lowering/  
├── scheduler/  
├── codegen/  
├── runtime/  
└── README.md

---

## ✅ Checklist

### Lowering

-  Conv → im2col + GEMM
    
-  Elementwise ops mapping
    

---

### Scheduler

-  Tile size config
    
-  Loop ordering
    
-  Memory layout transform
    

---

### Codegen

-  Generate CUDA code string
    
-  Compile with nvcc
    
-  Execute dynamically
    

---

## 📊 Deliverable

- Graph → CUDA kernel pipeline
    

---

## 🧠 Insight

> Compiler = lowering + scheduling + codegen

---

# Phase 6 — OS & Runtime

📁 `phase6_os_runtime/`

---

## 🎯 Mục tiêu

- Hiểu execution environment
    

---

## Checklist

-  Pinned memory
    
-  Async streams
    
-  mmap dataset
    
-  CPU affinity
    

---

## 🧠 Insight

> GPU nhanh nhưng OS có thể làm chậm

---

# 🔥 Phase 7 — Real ML Compilers

📁 `phase7_real_compilers/`

---

## 🎯 Mục tiêu

- Kết nối với thực tế industry
    

---

## Checklist

### Triton

-  Viết kernel
    
-  Tune block
    

---

### TVM

-  Schedule conv
    
-  Auto-tuning
    

---

### MLIR

-  IR concept
    
-  Lowering pipeline
    

---

## 🧠 Insight

> Compiler hiện đại = search + optimization

---

# 🔥 Phase 8 — Capstone: AI Compiler System

📁 `phase8_ai_compiler/`

---

## 🎯 Mục tiêu

Build:

> **Mini PyTorch + XLA + Triton hybrid**

---

## 📁 Structure

phase8_ai_compiler/  
├── frontend/  
├── ir/  
├── passes/  
├── lowering/  
├── backend/  
├── runtime/  
└── README.md

---

## ✅ Checklist

-  Graph IR
    
-  Optimization passes
    
-  Lowering
    
-  CUDA codegen
    
-  Runtime execution
    
-  Benchmark vs PyTorch
    

---

## 📊 Deliverable

- End-to-end pipeline
    
- Performance comparison
    

---

## 🧠 Insight cuối cùng

> Bạn không còn “dùng AI framework”  
> 👉 bạn đang **xây framework**