## Hi, I'm Jintao Wang 👋

MS Computer Science student at **Northwestern University** (expected March 2028) and research assistant in the [**MAGICS Lab**](https://magics.cs.northwestern.edu/) ([@MAGICS-LAB](https://github.com/MAGICS-LAB)), working on **inference optimization and on-device model deployment**: CUDA kernels, PyTorch custom ops, and TensorRT on Jetson.

🔍 Seeking **Summer 2027** internships in AI infrastructure, inference optimization, robotics / edge deployment, and backend systems.

### Highlights

| Project | What I did | Result |
|---|---|---|
| [**RMSNorm: CUDA kernel → PyTorch → torch.compile → TensorRT**](https://github.com/hhhhaa19/ai_infra) | Profiled with Nsight Compute / SASS; registered via `TORCH_LIBRARY` with a Meta impl; fused add + RMSNorm; TensorRT plugin + ONNX custom node | 4.1× over eager, ~94% of Orin peak bandwidth; matches Inductor's fused kernel time |
| [**Hand-written FP32 GEMM**](https://github.com/hhhhaa19/ai_infra) | Shared-memory / register tiling, bank-conflict removal, double buffering | 408 → 2895 GFLOPS, **85% of cuBLAS** on Jetson AGX Orin |
| **On-device ACT robot policy** (in progress) | LeRobot ACT → ONNX → TensorRT FP16 + CUDA Graphs on Jetson AGX Orin | 17.0 ms → **3.70 ms** latency |
| **Zero-shot video classification** (project lead) | Attention-variance-based drift calibration for VLMs; DDP on a Slurm cluster | 41.52% on HMDB51; first-author manuscript |

📚 Study notes on GEMM, Softmax, FlashAttention, TensorRT deployment and LLM inference: **[hhhhaa19.github.io/ai_infra](https://hhhhaa19.github.io/ai_infra/)**

### Tech

**GPU & kernels:** CUDA C++, CUB, Nsight Systems / Compute, SASS · **Deployment:** TensorRT, ONNX / ONNX Runtime, Jetson AGX Orin · **PyTorch:** C++/CUDA extensions, torch.compile, CUDA Graphs · **Backend:** FastAPI, RabbitMQ, Redis, PostgreSQL, Docker · **Languages:** C/C++, Python, Java

### Contact

[LinkedIn](https://www.linkedin.com/in/jintao-wang-nu) · jintaowang2028@u.northwestern.edu
