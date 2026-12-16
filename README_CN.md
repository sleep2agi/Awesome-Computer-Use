# Awesome Computer Use [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](./README.md) | **简体中文**

> 系统精选 **Computer-Use Agent（桌面与跨端操控智能体）**、GUI 视觉定位模型、操作系统级自动化框架、沙盒虚拟化基础设施、核心协议、权威榜单与工程论文。

*最后更新：2026 年 12 月*

---

## 目录

- [2026 四大技术流派总览](#2026-四大技术流派总览)
- [闭源旗舰 Computer-Use 方案](#闭源旗舰-computer-use-方案)
- [开源 Computer-Use 框架与 Harness](#开源-computer-use-框架与-harness)
- [开源权重 GUI 与视觉-动作模型](#开源权重-gui-与视觉-动作模型)
- [屏幕解析、语义协议与后台无干扰驱动](#屏幕解析语义协议与后台无干扰驱动)
- [OS 沙盒与虚拟化基础设施](#os-沙盒与虚拟化基础设施)
- [移动端与跨平台 GUI Agent](#移动端与跨平台-gui-agent)
- [权威评测基准与榜单](#权威评测基准与榜单)
- [核心论文与工程深潜](#核心论文与工程深潜)
- [相关 Awesome 系列仓库](#相关-awesome-系列仓库)

---

## 2026 四大技术流派总览

| 技术流派 | 感知与执行机制 | 核心优势 | 主要短板与权衡 |
| :--- | :--- | :--- | :--- |
| **纯视觉像素流（Pixel-to-Action）** | 原始截屏 → VLM 直接输出 `(x, y)` 点击与键鼠事件 | 100% 跨系统；游戏、Canvas、自绘 UI 都能点 | Vision Token 成本高；4K HiDPI 与窗口缩放易坐标漂移 |
| **结构化语义树流（A11y / UIA / CUP）** | 直读 OS 无障碍树（`AXUIElement` / Windows UIA / AT-SPI2） | 毫秒级响应；完全免疫 DPI 缩放与窗口位移 | 原始无障碍树 JSON 极臃肿需重度剪枝；自绘软件易丢节点 |
| **混合双模 + CLI / MCP 流（生产默认）** | 能走 CLI / API / MCP 绝不瞎点 → 剪枝语义树主控 → 截屏兜底 | 真实机器上最快、最省 Token、稳定性最高 | 依赖高质量 OS 驱动与 Harness 编排工程 |
| **编排式专模协作流（Planner + Grounder）** | 旗舰规划大模型 + 8B–32B 定位专模（配合局部放大 Zoom-in） | 4K 专业软件精准点击（ScreenSpot-Pro）刷榜主力 | 多模型串联带来额外延迟与路由复杂度 |

---

## 闭源旗舰 Computer-Use 方案

- **Anthropic Claude Computer Use & Cowork** — 原生桌面 GUI 操控与 Claude Code CLI/MCP 深度协同，领跑 OSWorld-Verified 与 OSWorld 2.0（Opus 5 / 5.5 与 Fable 5 家族）。[官方示例仓](https://github.com/anthropics/claude-quickstarts)
- **OpenAI Codex Computer Use & Skydive** — Codex 原生后台无干扰 macOS 桌面操控，以及 Skydive 实时全双工语音+视频流高速桌面操控。[Codex 仓库](https://github.com/openai/codex) · [Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive/blob/main/README_CN.md)
- **Google Gemini Computer Use** — 深度融入 Gemini 3.x / Flash 系列与 Chrome Skills 的原生多模态计算机操控能力。[Google AI](https://ai.google.dev/)
- **Anthropic Claude Quickstarts（Computer Use Demo）** — 官方参考 Docker 桌面沙盒与完整工具调用闭环。[GitHub](https://github.com/anthropics/claude-quickstarts)

---

## 开源 Computer-Use 框架与 Harness

- [**UI-TARS Desktop**](https://github.com/bytedance/UI-TARS-desktop) — 字节跳动开源多模态 AI Agent 桌面全栈，打通 GUI 模型、MCP 工具与本地/云端执行（`~40k ★`）。
- [**Cua (trycua/cua)**](https://github.com/trycua/cua) — 开源 Computer-Use 2.0 基础设施，提供跨 OS 驱动、轻量 macOS/Linux 沙盒与训练评测基准（`~36k ★`）。
- [**Vercel Agent Desktop**](https://github.com/vercel-labs/agent-desktop) — Vercel Labs 推出的极简、面向 AI Agent 设计的桌面操控 CLI（`~29k ★`）。
- [**Screenpipe**](https://github.com/screenpipe/screenpipe) — 本地优先持续录屏录音引擎，自动发现日常重复电脑操作并转化为自动化流程（`~23k ★`）。
- [**Agent S (simular-ai/Agent-S)**](https://github.com/simular-ai/Agent-S) — 头部开源通用 Computer-Use 框架（Agent S / S2 / S3），具备分层规划与经验记忆能力（`~13k ★`）。
- [**Microsoft FreeHand**](https://github.com/microsoft/FreeHand) — 微软研究院将“苦涩的教训”落地到 Agent Harness 的新作，去掉死板预设工作流以释放前沿模型上限（`~12k ★`）。[项目主页](https://microsoft.github.io/FreeHand/)
- [**Self-Operating Computer**](https://github.com/OthersideAI/self-operating-computer) — 早期开源标杆框架，让多模态大模型直接看屏操作电脑（`~10k ★`）。
- [**Microsoft UFO³**](https://github.com/microsoft/UFO) — 微软面向 Windows UI Automation（UIA）与 Office 生态深度定制的桌面 Agent 集群框架（`~10k ★`）。
- [**LobsterAI**](https://github.com/netease-youdao/LobsterAI) — 网易有道开源本地优先桌面 AI Agent，支持原生 Office 编辑、浏览器与桌面操控（`~6.7k ★`）。
- [**autoMate**](https://github.com/yuruotong1/autoMate) — 结合 Computer Use Agent 与 OmniParser 的本地桌面自动化助手（`~4k ★`）。
- [**TuriX-CUA**](https://github.com/TurixAI/TuriX-CUA) — 开源桌面 Computer-Use Agent 框架与实战配方（`~3.2k ★`）。
- [**E2B Open Computer Use**](https://github.com/e2b-dev/open-computer-use) — 基于开源模型与 E2B Desktop Sandbox 的参考级桌面 Agent（`~2.4k ★`）。
- [**browser-use / macOS-use**](https://github.com/browser-use/macOS-use) — 通过系统无障碍接口让 AI Agent 直接操作原生 macOS 应用（`~2k ★`）。
- [**AMAP-ML LongHorizon-Harness**](https://github.com/AMAP-ML/LongHorizon-Harness) — 专攻超长程跨桌面应用 + CLI 任务的持久化 Computer-Use Harness（`~1.9k ★`）。

---

## 开源权重 GUI 与视觉-动作模型

- [**UI-TARS**](https://github.com/bytedance/UI-TARS) — 字节跳动原生端到端 GUI Agent 模型家族，覆盖桌面、Web 与移动端的视觉定位与推理（`~11.7k ★`）。
- [**Microsoft Fara (Fara 1.5)**](https://github.com/microsoft/fara) — 微软开源的前沿 Computer-Use 专模家族（`~6.3k ★`）。
- [**Qwen-UI-Agent / Qwen3.8**](https://arxiv.org/html/2607.28227) — 阿里通义团队混合 GUI + CLI 操控模型，在 OSWorld-Verified（~79.5%–86.1%）与 4K ScreenSpot-Pro（~81.5%）均表现顶尖。
- [**ShowUI**](https://github.com/showlab/ShowUI) — CVPR 2025 开源视觉-语言-动作（VLA）GUI 模型，主打高效视觉 Token 筛选（`~1.9k ★`）。
- [**UI-Venus**](https://github.com/inclusionAI/UI-Venus) — 覆盖移动端、网页与桌面操作系统的通用基础 GUI Agent 模型（`~1.1k ★`）。
- [**OS-Atlas**](https://github.com/OS-Copilot/OS-Atlas) — 面向通用 GUI Agent 的跨平台动作基础模型与大规模定位语料库。
- **Holo3-35B-A3B（H Company）** — 开源权重 MoE Computer-Use 专模，在 OSWorld-Verified 实测拿到 ~82.6%。

---

## 屏幕解析、语义协议与后台无干扰驱动

- [**Microsoft OmniParser**](https://github.com/microsoft/OmniParser) — 纯视觉屏幕解析神器，将原始截屏转化为结构化可交互控件框与图标语义说明（`~25.7k ★`）。
- [**amontlabs / lcu**](https://github.com/amontlabs/lcu) — 解耦版 Codex 风格 macOS Computer-Use 驱动，支持在任意 Harness 内后台操控应用且不抢占用户实体鼠标（`~2.6k ★`）。
- [**Computer Use Protocol (CUP)**](https://github.com/computeruseprotocol) — 精简跨平台语义树协议，将原始 OS 无障碍 JSON 体积压缩 95%+，实现毫秒级低成本感知。

---

## OS 沙盒与虚拟化基础设施

- [**E2B**](https://github.com/e2b-dev/E2B) 与 [**E2B Desktop**](https://github.com/e2b-dev/desktop) — 基于 Firecracker 微虚拟机的隔离 Linux 图形桌面沙盒，适合高并发 RL 训练与云端生产 Agent（`~15.3k ★`）。
- [**OpenAI Tart（原 Cirrus Tart）**](https://github.com/openai/tart) — 基于 Apple Virtualization Framework 的 Apple Silicon 轻量 macOS / Linux 虚拟机（`~8.3k ★`）。
- [**Cua Lume / Sandboxes**](https://github.com/trycua/cua) — 专为 Computer-Use Agent 打造的 Apple Silicon macOS & Linux 轻量 VM，彻底规避宿主机 TCC 权限冲突。

---

## 移动端与跨平台 GUI Agent

- [**Open-AutoGLM（智谱 / Z.ai）**](https://github.com/zai-org/Open-AutoGLM) — 开源手机 Agent 模型与框架，实现跨 App 自主手机操作（`~26.8k ★`）。
- [**Mobile-Agent（X-PLUG）**](https://github.com/X-PLUG/MobileAgent) — 多代开源移动端 GUI Agent 家族，融合视觉感知与自我进化机制（`~9.4k ★`）。

---

## 权威评测基准与榜单

- [**OSWorld / OSWorld-Verified / OSWorld 2.0**](https://github.com/xlang-ai/OSWorld) — 最具代表性的真实操作系统基准（Ubuntu / Windows / macOS）。虽然短任务版 OSWorld-Verified（369 题）头部已冲至 85%–90%+，但在长程跨应用 **OSWorld 2.0**（108 题、平均 ~318 次工具调用）上，最强模型的完整通关率（Binary）仍低于 50%。[官网](http://osworld-v1.xlang.ai/) · [BenchLM 实时榜](https://benchlm.ai/benchmarks/osworld-verified) · [OSWorld 2.0 榜单分析](https://presenc.ai/research/osworld-computer-use-leaderboard-2026)
- [**ScreenSpot-Pro 定位榜单**](https://gui-agent.github.io/grounding-leaderboard/) — 聚焦 4K 高分屏与 CAD/IDE/创意类专业软件的高精度 GUI 落点基准。

---

## 核心论文与工程深潜

- **OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments**（NeurIPS 2024）— [GitHub](https://github.com/xlang-ai/OSWorld)
- **Qwen-UI-Agent: Hybrid GUI + CLI Computer-Use 技术报告**（2026）— [arXiv:2607.28227](https://arxiv.org/html/2607.28227)
- **Microsoft FreeHand 系列论文**（2026-12）— [arXiv:2612.02442](https://arxiv.org/abs/2612.02442) · [arXiv:2612.05657](https://arxiv.org/abs/2612.05657)
- **Computer Use That Doesn't Take Over Your Mac** — 深度解析 macOS 虚拟显示器与后台事件路由的实战博文。[原文](https://huytieu.com/blog/computer-use-that-doesnt-take-over-your-mac/)

---

## 相关 Awesome 系列仓库

- [Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive/blob/main/README_CN.md) — OpenAI Skydive 与实时语音+视频流桌面操控开源平替全景。
- [Awesome-Decision-Models](https://github.com/sleep2agi/Awesome-Decision-Models/blob/main/README_CN.md) — Decision 决策大模型（System 1 快脑层）、开源路由引擎与结构化表格预测模型。
- [Awesome-Voice-AI](https://github.com/sleep2agi/Awesome-Voice-AI/blob/main/README_CN.md) — 超低延迟端侧 TTS、声音克隆、实时语音 Agent、流式 ASR 与全模态音频模型。
- [Awesome-Browser-Use](https://github.com/sleep2agi/Awesome-Browser-Use/blob/main/README_CN.md) — Browser-Use 智能体、浏览器 MCP/CLI 驱动、无头反检测基建与网页抽取引擎。

---

## 许可协议

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

在法律允许的最大范围内，**Sleep2AGI** 放弃对本整理清单的一切著作权及相关权利（CC0-1.0 公共领域贡献）。
