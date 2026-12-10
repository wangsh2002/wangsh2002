<div align="center">

# Shenghan Wang

**LLM Post-Training · Agentic RL · RL Training & Inference Infra**

<p>
  <img src="https://img.shields.io/badge/BUPT-M.S.%20Candidate-1e293b?style=flat-square" alt="BUPT" />
  <img src="https://img.shields.io/badge/Ex--Xiaomi-LLM%20Post--Training%20Intern-0f172a?style=flat-square" alt="Xiaomi" />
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
- **RL & Serving Infra** — Asynchronous rollout orchestration, trajectory/reward pipelines, Ray, vLLM / SGLang, FSDP / Megatron-LM
- **Multimodal Alignment** — Cross-modal feature projection and Soft Tokens inference compression (`-90%` tokens, `TTFT < 500ms`)

---

### Open-Source Contributions

| Repository | Subsystem | Contribution | PR |
| :--- | :--- | :--- | :--- |
| [**areal-project/AReaL**](https://github.com/areal-project/AReaL) | Agentic RL Proxy / Reward | Skip incomplete interactions during turn-level reward discounting so failed/in-flight requests do not over-discount exported turns | [#2122](https://github.com/areal-project/AReaL/pull/2122) |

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
  <img src="https://img.shields.io/badge/Ray-1e293b?style=flat-square&logo=ray&logoColor=028cf0" alt="Ray" />
  <img src="https://img.shields.io/badge/vLLM%20%2F%20SGLang-1e293b?style=flat-square" alt="vLLM / SGLang" />
  <img src="https://img.shields.io/badge/FSDP%20%2F%20DeepSpeed-1e293b?style=flat-square" alt="FSDP / DeepSpeed" />
  <img src="https://img.shields.io/badge/Transformers-1e293b?style=flat-square&logo=huggingface&logoColor=ffd21e" alt="Transformers" />
  <img src="https://img.shields.io/badge/Linux-1e293b?style=flat-square&logo=linux&logoColor=white" alt="Linux" />
  <img src="https://img.shields.io/badge/Docker-1e293b?style=flat-square&logo=docker&logoColor=2496ed" alt="Docker" />
</p>
