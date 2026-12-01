## Hi, I’m qescccczmr.

I optimize GPU kernels and distributed inference for mixture-of-experts models.
I also work on aligning GLM-5.3-Flash training in XTuner with rollouts served by LMDeploy.

![GitHub Stats](./profile/stats.svg)

## Selected open-source features

PR status as of December 1, 2026.

| Project / Area | Status | Feature |
| --- | --- | --- |
| LMDeploy · KV cache | 🟣 Merged | [#5197 Expose Mooncake cache loads and transfer failures in Prometheus](https://github.com/InternLM/lmdeploy/pull/5197) |
| XTuner · RL rollout | 🟣 Merged | [#2335 Configure LMDeploy’s SSM prefix cache from XTuner](https://github.com/InternLM/xtuner/pull/2335) |
| XTuner & LMDeploy · GLM-5.3-Flash KPool | 🟣 Merged | [XTuner #2307 Select FP8 or BF16 KPool during training](https://github.com/InternLM/xtuner/pull/2307) · [LMDeploy #5115 Select BF16 KPool during rollout](https://github.com/InternLM/lmdeploy/pull/5115) |
| LMDeploy · GLM-5.3-Flash | 🟣 Merged | [#4968 Run GLM-5.3-Flash with the PyTorch backend](https://github.com/InternLM/lmdeploy/pull/4968) · [#5045 Enable an FP8 MLA cache](https://github.com/InternLM/lmdeploy/pull/5045) |
| LMDeploy · Kimi-K2.6 | 🟣 Merged | [#4846 Run Kimi-K2.6 with the PyTorch backend](https://github.com/InternLM/lmdeploy/pull/4846) |
| LMDeploy · Quantization | 🟣 Merged | [#4897 TurboMind W4A16 backend for AWQ linear layers](https://github.com/InternLM/lmdeploy/pull/4897) |
| LMDeploy · Distributed inference | 🟣 Merged | [#4915 Add a symmetric-memory all-gather backend for LM-head logits](https://github.com/InternLM/lmdeploy/pull/4915) |
| Triton_Grouped_GEMM | 🟣 Merged | [BF16 and FP8 grouped GEMM kernels in Triton](https://github.com/DeepLink-org/Triton_Grouped_GEMM)<br>[M-grouped and K-grouped layouts with TMA support](https://github.com/DeepLink-org/Triton_Grouped_GEMM) |
| DLBlas · Triton kernels | 🟣 Merged | [#66 Token permutation and unpermutation operators](https://github.com/DeepLink-org/DLBlas/pull/66) · [#60 GRPO loss backward kernel](https://github.com/DeepLink-org/DLBlas/pull/60) |
| Miles & LMDeploy · Colocated PPO | 🟢 Open | [Miles #4661 Add an LMDeploy rollout backend](https://github.com/radixark/miles/pull/4661) · [LMDeploy #5085 Support the synchronous PPO serving protocol](https://github.com/InternLM/lmdeploy/pull/5085) |
| XTuner & LMDeploy · Numerical alignment | 🟢 Open | Add an opt-in mode for GLM-5.3 KDA projection and output-head alignment in [XTuner #2326](https://github.com/InternLM/xtuner/pull/2326) and [LMDeploy #5166](https://github.com/InternLM/lmdeploy/pull/5166) |
| LMDeploy · GLM-5.3 vision | 🟢 Open | [#5168 Add experimental vision operators for attention, RoPE and the projector](https://github.com/InternLM/lmdeploy/pull/5168) |
| LMDeploy · MoE backends | 🟢 Open | [#4947 Add a CuTeDSL backend for W4A16 MoE](https://github.com/InternLM/lmdeploy/pull/4947) |
| DeepSeek DeepGEMM · Grouped GEMM | 🟢 Open | [#350 Add an API that recommends alignment for small-M grouped GEMM on SM90](https://github.com/deepseek-ai/DeepGEMM/pull/350) |

---

### Contribution history

- [LMDeploy](https://github.com/InternLM/lmdeploy/pulls?q=is%3Apr+author%3Aqescccczmr)
- [XTuner](https://github.com/InternLM/xtuner/pulls?q=is%3Apr+author%3Aqescccczmr)
- [vLLM DeepGEMM](https://github.com/vllm-project/DeepGEMM/pulls?q=is%3Apr+author%3Aqescccczmr) · [DeepSeek DeepGEMM](https://github.com/deepseek-ai/DeepGEMM/pulls?q=is%3Apr+author%3Aqescccczmr)
- [Miles](https://github.com/radixark/miles/pulls?q=is%3Apr+author%3Aqescccczmr)
- [DLBlas](https://github.com/DeepLink-org/DLBlas/pulls?q=is%3Apr+author%3Aqescccczmr)
- [Triton_Grouped_GEMM commits](https://github.com/DeepLink-org/Triton_Grouped_GEMM/commits/main/?author=qescccczmr)
- [All public PRs](https://github.com/search?q=is%3Apr+is%3Apublic+author%3Aqescccczmr&type=pullrequests)
