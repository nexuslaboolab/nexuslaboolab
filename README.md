<p align="center">
  <img src="./assets/github_banner_1280x360.png" alt="Nexus Laboo — Local AI & Hardware Lab" width="100%" />
</p>

<h1 align="center">Nexus Laboo</h1>

<p align="center">
  <strong>Real consumer hardware. Raw logs. Zero hype.</strong><br/>
  16GB GPU 実機検証 ・ ローカルLLMベンチマーク ・ オープン電子工作DIY
</p>

<p align="center">
  <a href="https://www.youtube.com/@nexuslaboolab"><img src="https://img.shields.io/badge/YouTube-%40nexuslaboolab-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube" /></a>
  <a href="https://note.com/nexuslaboo"><img src="https://img.shields.io/badge/note-nexuslaboo-41C9B4?style=flat-square" alt="note" /></a>
  <a href="https://github.com/nexuslaboolab"><img src="https://img.shields.io/badge/GitHub-nexuslaboolab-0A192F?style=flat-square&logo=github" alt="GitHub" /></a>
  <img src="https://img.shields.io/badge/GPU-RX%209060%20XT%2016GB-ED1C24?style=flat-square" alt="RX 9060 XT 16GB" />
  <img src="https://img.shields.io/badge/Stack-ROCm%20%7C%20Vulkan%20%7C%20ESP32--S3-00B4D8?style=flat-square" alt="Stack" />
</p>

---

## About / ラボについて

**Nexus Laboo** tests local LLMs, open runtimes, and small hardware gadgets on everyday consumer gear—not rented H100 clusters.

- **Primary-source measured numbers**: Every chart links back to the exact runtime commit SHA, settings, and raw JSON output.
- **Honest trade-offs & failures**: OOM crashes, slow cold prefills, broken tool calls, and driver quirks are published right beside the wins.
- **Reproducible by default**: Scripts, configs, and companion walkthroughs are shared so you can verify them on your own desk.

---

## Primary Testbed / 主な検証環境

| Component | Spec |
| :--- | :--- |
| **GPU** | AMD Radeon RX 9060 XT (16 GB VRAM, `gfx1200`) |
| **CPU / RAM** | AMD Ryzen 7 PRO 6850U / 32 GB physical (`~27 GiB` usable on Linux) |
| **OS / Compute** | Ubuntu 26.04.1 LTS / ROCm 7.2.4 / Mesa RADV Vulkan 1.4 |
| **Edge & Radio** | ESP32-S3 (`Knob-Touch-LCD-1.8` / `T-Deck`), `RTL-SDR`, `ATS-Mini` |

*(Power metrics shown in benchmarks report GPU board power only unless explicitly noted as wall power.)*

---

## Episode Companion Index / 動画連動リポジトリ（予定含む）

| Episode | Topic | Status |
| :--- | :--- | :---: |
| [**Ep.01**](https://github.com/nexuslaboolab/ep01-rx9060xt-16gb-nvidia-dory2-cascade3-bench) | **16GB GPU 6-Model Local AI Showdown + Strata v0.2.37 A/B** (`NVIDIA Dory 2.0 4B` / `Cascade 3 30B` / `Bonsai 2.5` / `Gemma 4` / `Qwen4-35B-A3B`) | Live (Dec 25) |
| [**Ep.02**](https://github.com/nexuslaboolab/ep02-janas-llm-qwen3-80b-minipc-bench) | **80B MoE (`Qwen3-Next-80B-A3B`) on 32GB RAM via NVMe Streaming** (`Janas-LLM` vs `llama.cpp` on AMD) | Bench Repo Live |
| **Ep.03** | **AI-EDC: Ultra-Light Edge AI** (`LFM3/DFlash2` & `Gemma 4 E2B/E4B` via `LiteRT-LM`) × **ESP32-S3 Rotary Knob Controller** | In Progress |
| **Ep.04** | **ESP32-S3 Rotary Knob 3D Globe × Live AIS / ADS-B** (RTL-SDR RF mode + Internet fallback mode) | Planned |

---

## Links / リンク

- **Articles & Field Notes (JA)**: [note.com/nexuslaboo](https://note.com/nexuslaboo)
- **YouTube (Ch.2)**: [youtube.com/@nexuslaboolab](https://www.youtube.com/@nexuslaboolab)

---

<sub>All published assets and scripts are created for open technical learning. Please verify safety, RF regulations, and upstream licenses before running hardware or model experiments.</sub>
