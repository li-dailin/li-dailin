## Hi, I'm Dailin

M.S. student working on systems performance modeling, and efficient ML inference.

### GPU Performance Modeling

| | | |
| :-: | :-: | :-- |
| [hopper-gemm-perf-model](https://github.com/li-dailin/hopper-gemm-perf-model) | [C++17 · Triton](https://github.com/li-dailin/hopper-gemm-perf-model) | Analytical SM90 CTA/pipeline latency model and Triton vs. cuBLAS benchmark on H200. |
<!-- Add rows below once PRs are opened:
| [Triton](https://github.com/triton-lang/triton) | [#XXXX](https://github.com/triton-lang/triton/pull/XXXX) | Fold first-iteration `tl.dot` branches in TTIR to preserve Hopper/Blackwell pipelining. |
| [Triton Proton](https://github.com/triton-lang/triton) | [#XXXX](https://github.com/triton-lang/triton/pull/XXXX) | Parameterize SM80 peak FLOPS by SM count and clock rate instead of hardcoding A100. |
-->

### LLM Inference Systems

| | | |
| :-: | :-: | :-- |
| [sglang-hicache-stateful-replay](https://github.com/li-dailin/sglang-hicache-stateful-replay) | [Python](https://github.com/li-dailin/sglang-hicache-stateful-replay) | Prefix-tree cache warm-up synthesis and paired TTFT evaluation for SGLang HiCache. |
<!-- Add rows below once PRs are opened:
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | [#XXXX](https://github.com/flashinfer-ai/flashinfer/pull/XXXX) | Allow `qo_seqlen > kv_seqlen` in non-causal `attention_flops`. |
-->
