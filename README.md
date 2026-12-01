## Hi, I’m qescccczmr.

I optimize GPU kernels and distributed inference for mixture-of-experts models.
I also work on aligning GLM-5.3-Flash training in XTuner with rollouts served by LMDeploy.

![GitHub Stats](./profile/stats.svg)

## Open-source Work

Selected contributions as of December 1, 2026.

| Project / Area | Status | Contributions |
| --- | --- | --- |
| LMDeploy · RL replay | 🟣 Merged | [#5198 Preserve routed expert IDs when scoring a prompt for replay](https://github.com/InternLM/lmdeploy/pull/5198) |
| LMDeploy · KV cache | 🟣 Merged | [#5197 Report tokens loaded from Mooncake and count failed cache loads and saves](https://github.com/InternLM/lmdeploy/pull/5197) |
| XTuner · RL rollout | 🟣 Merged | [#2335 Expose LMDeploy’s SSM prefix-cache controls](https://github.com/InternLM/xtuner/pull/2335) |
| XTuner & LMDeploy · GLM-5.3-Flash KPool | 🟣 Merged | [XTuner #2307 Select FP8 or BF16 KPool during training](https://github.com/InternLM/xtuner/pull/2307) · [LMDeploy #5115 Select BF16 KPool during rollout](https://github.com/InternLM/lmdeploy/pull/5115) · [LMDeploy #5067 Bound scoring shapes to limit JIT specialization](https://github.com/InternLM/lmdeploy/pull/5067) |
| vLLM DeepGEMM · SM90 FP8 MegaMoE | 🟢 Open | [#70 Use 2 KiB dispatch transfers, reducing p99 inter-token latency from 103 to 86 ms in an 8×H200 GLM-5.3-Flash replay](https://github.com/vllm-project/DeepGEMM/pull/70) · [#77 Lower L2 cache priority for M16 expert weights](https://github.com/vllm-project/DeepGEMM/pull/77) |
| Miles & LMDeploy · Colocated PPO | 🟢 Open | [Miles #4661 Add an LMDeploy rollout backend](https://github.com/radixark/miles/pull/4661) · [LMDeploy #5085 Support the synchronous PPO serving protocol](https://github.com/InternLM/lmdeploy/pull/5085) |
| XTuner & LMDeploy · Numerical alignment | 🟢 Open | Align GLM-5.3 KDA projections and the output head in [XTuner #2326](https://github.com/InternLM/xtuner/pull/2326) and [LMDeploy #5166](https://github.com/InternLM/lmdeploy/pull/5166) · [XTuner #2300 Match FP8 MoE activation rounding to serving](https://github.com/InternLM/xtuner/pull/2300) |
| LMDeploy · GLM-5.3-Flash | 🟣 Merged | [#4968 Model support](https://github.com/InternLM/lmdeploy/pull/4968) · [#5027 Inference optimizations](https://github.com/InternLM/lmdeploy/pull/5027) · [#5045 FP8 MLA cache](https://github.com/InternLM/lmdeploy/pull/5045) |
| LMDeploy · Kimi-K2.6 | 🟣 Merged | [#4846 PyTorch backend support](https://github.com/InternLM/lmdeploy/pull/4846) |
| LMDeploy · Quantization | 🟣 Merged | [#4897 TurboMind W4A16 backend for AWQ linear](https://github.com/InternLM/lmdeploy/pull/4897) |
| LMDeploy · Distributed inference | 🟣 Merged | [#5071 Skip dummy and padded tokens in DeepEP low-latency dispatch](https://github.com/InternLM/lmdeploy/pull/5071) · [#4915 Symmetric-memory LM-head all-gather](https://github.com/InternLM/lmdeploy/pull/4915) |
| LMDeploy · GPU kernels | 🟢 Open | [#5108 Optimize GLM-5.3-Flash decode on SM90](https://github.com/InternLM/lmdeploy/pull/5108) · [#4947 CuTeDSL W4A16 MoE backend](https://github.com/InternLM/lmdeploy/pull/4947) · [#4956 FP8 MoE decode optimizations](https://github.com/InternLM/lmdeploy/pull/4956) |
| LMDeploy · KDA | 🟢 Open | [#5050 Unified KDA prefill with optional FlashKDA checkpoints](https://github.com/InternLM/lmdeploy/pull/5050) · [#5073 FlashKDA Docker integration](https://github.com/InternLM/lmdeploy/pull/5073) |
| DeepSeek DeepGEMM · Grouped GEMM | 🟢 Open | [#350 Shape-aware alignment for SM90 small-M grouped GEMM](https://github.com/deepseek-ai/DeepGEMM/pull/350) |
| Triton_Grouped_GEMM | 🟣 Merged | [Optimized BF16/FP8 grouped GEMM kernels in Triton.](https://github.com/DeepLink-org/Triton_Grouped_GEMM)<br>[M-grouped / K-grouped · TMA support](https://github.com/DeepLink-org/Triton_Grouped_GEMM) |
| DLBlas · Triton kernels | 🟣 Merged | [#140 MatterSim optimizations](https://github.com/DeepLink-org/DLBlas/pull/140) · [#66 Permute / unpermute](https://github.com/DeepLink-org/DLBlas/pull/66) · [#60 GRPO loss backward](https://github.com/DeepLink-org/DLBlas/pull/60) |

---

### Contribution history

- [LMDeploy](https://github.com/InternLM/lmdeploy/pulls?q=is%3Apr+author%3Aqescccczmr)
- [XTuner](https://github.com/InternLM/xtuner/pulls?q=is%3Apr+author%3Aqescccczmr)
- [vLLM DeepGEMM](https://github.com/vllm-project/DeepGEMM/pulls?q=is%3Apr+author%3Aqescccczmr) · [DeepSeek DeepGEMM](https://github.com/deepseek-ai/DeepGEMM/pulls?q=is%3Apr+author%3Aqescccczmr)
- [Miles](https://github.com/radixark/miles/pulls?q=is%3Apr+author%3Aqescccczmr)
- [DLBlas](https://github.com/DeepLink-org/DLBlas/pulls?q=is%3Apr+author%3Aqescccczmr)
- [Triton_Grouped_GEMM commits](https://github.com/DeepLink-org/Triton_Grouped_GEMM/commits/main/?author=qescccczmr)
- [All public PRs](https://github.com/search?q=is%3Apr+is%3Apublic+author%3Aqescccczmr&type=pullrequests)
