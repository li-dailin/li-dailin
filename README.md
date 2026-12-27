## Hi, I'm Dailin

I'm a master's student working on systems performance modeling and efficient ML inference.

### GPU Performance Modeling

| Project | Code | What I worked on |
| :-- | :-- | :-- |
| [Hopper GEMM](https://github.com/li-dailin/hopper-gemm-perf-model) | C++17 · Triton | Modeled CTA residency and asynchronous pipelines on SM90. Compared predictions with H200 measurements and benchmarked the kernels against cuBLAS. |
| [Triton](https://github.com/triton-lang/triton) | [PR #13423](https://github.com/triton-lang/triton/pull/13423) · Open | Folded redundant first-iteration dot branches in TTIR. Checked WGMMA waits on SM90 and TMEM traffic on SM100 through offline compilation. |

### LLM Inference Systems

| Project | Code | What I worked on |
| :-- | :-- | :-- |
| [SGLang HiCache replay](https://github.com/li-dailin/sglang-hicache-stateful-replay) | Python | Reconstructed prefix cache state from request traces and measured how closely replay reproduced time to first token on an RTX 4090. |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | [PR #11358](https://github.com/flashinfer-ai/flashinfer/pull/11358) · Open | Fixed non-causal attention FLOP accounting for query sequences longer than the KV sequence and added regression tests. |
