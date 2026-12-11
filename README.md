<div align="center">

# Shenghan Wang

**LLM Post-Training · Agentic RL · RL Training & Inference Infra**

<p>
  <img src="https://img.shields.io/badge/BUPT-M.S.%20Candidate-1e293b?style=flat-square" alt="BUPT" />
  <img src="https://img.shields.io/badge/Ex--Xiaomi-LLM%20Post--Training%20Intern-0f172a?style=flat-square" alt="Xiaomi" />
  <a href="https://github.com/verl-project/verl-omni/pulls?q=is%3Apr+author%3Awangsh2002+is%3Amerged">
    <img src="https://img.shields.io/badge/Contributor-verl--omni-0f766e?style=flat-square&logo=github&logoColor=white" alt="verl-omni Contributor" />
  </a>
  <img src="https://img.shields.io/badge/Location-Beijing%2C%20China-334155?style=flat-square" alt="Location" />
  <a href="mailto:951208033@qq.com">
    <img src="https://img.shields.io/badge/Email-Contact-2563eb?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

</div>

---

### About & Focus

M.S. candidate at **Beijing University of Posts and Telecommunications (BUPT)** (B.Eng. in Computer Science, CUP-Beijing). Previously worked on **XiaoAI LLM Post-Training** at **Xiaomi**, shipping Agentic SFT, multi-turn function calling, GRPO, and multi-dimensional reward modeling across automotive, mobile, and IoT scenarios.

- **Agentic RL & Post-Training** — Multi-turn tool-use SFT, GRPO, multi-dimensional reward design, LLM-as-a-Judge calibration & evaluation loops
- **RL & Serving Infra** — Asynchronous rollout orchestration, trajectory/reward pipelines, Triton GPU kernels, Ray, vLLM / SGLang, FSDP / Megatron-LM
- **Multimodal Alignment** — Cross-modal feature projection and Soft Tokens inference compression (`-90%` tokens, `TTFT < 500ms`)

---

### Open-Source Contributions

| Repository | Subsystem | Contribution | PR | Status |
| :--- | :--- | :--- | :--- | :--- |
| [**verl-project/verl-omni**](https://github.com/verl-project/verl-omni) | Diffusion V1 Trainer / Rollout Correction | Exclude duplicated `_balance_is_pad` rows from driver-side rollout correction diagnostics and IS batch normalization | [#1062](https://github.com/verl-project/verl-omni/pull/1062) | **Merged** |
| [**verl-project/verl-omni**](https://github.com/verl-project/verl-omni) | Omni Distillation / Nitrobrew | Account for scalar and per-sequence rollout temperatures in Nitrobrew forward/reverse KL and backward gradients | [#1065](https://github.com/verl-project/verl-omni/pull/1065) | Open |
| [**areal-project/AReaL**](https://github.com/areal-project/AReaL) | Tree Attention / Triton Kernel | Two-stage Flash-Decoding split-K forward kernel + LSE combine for decode-shaped tree attention (up to `2.22x` E2E on `Qwen2.5-3B` 32k) | [#2125](https://github.com/areal-project/AReaL/pull/2125) | Open |
| [**areal-project/AReaL**](https://github.com/areal-project/AReaL) | Agentic RL Proxy / Reward | Skip incomplete interactions during turn-level reward discounting so failed/in-flight requests do not over-discount exported turns | [#2122](https://github.com/areal-project/AReaL/pull/2122) | Open |
| [**LMCache/LMCache**](https://github.com/LMCache/LMCache) | Distributed L2 Storage / DAX | Reject size-mismatched load destinations in `DaxCore.load_many_into` to prevent silent partial reads | [#7368](https://github.com/LMCache/LMCache/pull/7368) | Open |
| [**RLinf/RLinf**](https://github.com/RLinf/RLinf) | RL Algorithms / ReinForce++ | Fix EOS lookup flip axis (`flip(dims=[0])`), guard all-zero masks, and mask padding KL penalty in ReinForce++ | [#2087](https://github.com/RLinf/RLinf/pull/2087) | Open |

---

### Selected Projects

| Project | Focus | Highlights |
| :--- | :--- | :--- |
| [**iFLYAce**](https://github.com/wangsh2002/iFLYAce) | Multimodal Alignment & Inference | Feature-projection fusion (Whisper + Wav2Vec2-ER → Qwen) with two-stage alignment & Soft Tokens compression (`-90%` tokens, `TTFT < 500ms`) |
| [**codex-orchestrator**](https://github.com/wangsh2002/codex-orchestrator) | Agentic Workflow / Dev Infra | Low-token multi-tier local Codex CLI worker orchestration skill & Antigravity plugin with zero-polling live logs |

---

### Core Stack

<p>
  <img src="https://img.shields.io/badge/Python-1e293b?style=flat-square&logo=python&logoColor=38bdf8" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-1e293b?style=flat-square&logo=pytorch&logoColor=ee4c2c" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Triton-1e293b?style=flat-square" alt="Triton" />
  <img src="https://img.shields.io/badge/Ray-1e293b?style=flat-square&logo=ray&logoColor=028cf0" alt="Ray" />
  <img src="https://img.shields.io/badge/vLLM%20%2F%20SGLang-1e293b?style=flat-square" alt="vLLM / SGLang" />
  <img src="https://img.shields.io/badge/FSDP%20%2F%20DeepSpeed-1e293b?style=flat-square" alt="FSDP / DeepSpeed" />
  <img src="https://img.shields.io/badge/Transformers-1e293b?style=flat-square&logo=huggingface&logoColor=ffd21e" alt="Transformers" />
  <img src="https://img.shields.io/badge/Linux-1e293b?style=flat-square&logo=linux&logoColor=white" alt="Linux" />
  <img src="https://img.shields.io/badge/Docker-1e293b?style=flat-square&logo=docker&logoColor=2496ed" alt="Docker" />
</p>
