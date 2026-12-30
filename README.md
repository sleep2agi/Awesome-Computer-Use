# Awesome Computer Use [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**English** | [简体中文](./README_CN.md)

> A curated list of **Computer-Use Agents (CUAs)**, GUI grounding models, OS-level automation frameworks, sandboxes, protocols, benchmarks, and papers for AI agents operating real desktops and mobile devices.

*Last updated: December 2026*

---

## Contents

- [Four Architectural Paradigms (2026)](#four-architectural-paradigms-2026)
- [Closed-Source Frontier CUAs](#closed-source-frontier-cuas)
- [Open-Source Computer-Use Frameworks & Harnesses](#open-source-computer-use-frameworks--harnesses)
- [Open-Weight GUI & Vision-Action Models](#open-weight-gui--vision-action-models)
- [Screen Parsing, Protocols & Non-Intrusive Drivers](#screen-parsing-protocols--non-intrusive-drivers)
- [OS Sandboxes & Virtualization Infrastructure](#os-sandboxes--virtualization-infrastructure)
- [Mobile & Cross-Platform GUI Agents](#mobile--cross-platform-gui-agents)
- [Benchmarks & Leaderboards](#benchmarks--leaderboards)
- [Papers & Engineering Deep Dives](#papers--engineering-deep-dives)
- [Related Awesome Lists](#related-awesome-lists)

---

## Four Architectural Paradigms (2026)

| Paradigm | How the Agent Perceives & Acts | Strengths | Key Tradeoffs |
| --- | --- | --- | --- |
| **Pixel-to-Action (Pure Vision)** | Raw screenshots -> VLM outputs `(x, y)` clicks & keystrokes | 100% cross-OS; handles games, Canvas, and custom-drawn UIs | High vision token cost; coordinate drift under HiDPI/resizing |
| **Structured Semantic Tree (A11y / UIA / CUP)** | OS accessibility tree (`AXUIElement`, Windows UIA, AT-SPI2) | Millisecond latency; immune to DPI scaling & window moves | Raw A11y JSON is huge without pruning; custom apps drop nodes |
| **Hybrid Dual-Mode + CLI / MCP (Production Default)** | CLI / API / MCP first -> pruned semantic tree -> screenshot fallback | Fastest, cheapest, highest reliability on real machines | Requires clean OS driver + harness orchestration |
| **Orchestrated Planner + Grounder** | Frontier planner model + specialized 8B-32B grounding model with zoom-in | SOTA accuracy on 4K professional software (ScreenSpot-Pro) | Extra multi-model latency and routing complexity |

---

## Closed-Source Frontier CUAs

- **Anthropic Claude Computer Use & Cowork** — Native desktop GUI control paired with Claude Code CLI/MCP execution; leading OSWorld-Verified and OSWorld 2.0 (Opus 5 / 5.5 & Fable 5 family). [Quickstarts](https://github.com/anthropics/claude-quickstarts)
- **OpenAI Codex Computer Use & Skydive** — Background non-intrusive macOS computer use in Codex and full-duplex real-time voice + screen desktop control in Skydive. [Codex Repo](https://github.com/openai/codex) · [Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive)
- **Google Gemini Computer Use** — Native multimodal computer-use capabilities integrated across Gemini 3.x / Flash models and Chrome Skills. [Google AI](https://ai.google.dev/)
- **Anthropic Claude Quickstarts (Computer Use Demo)** — Official reference Docker desktop sandbox and tool-use loop for Anthropic Computer Use. [GitHub](https://github.com/anthropics/claude-quickstarts)

---

## Open-Source Computer-Use Frameworks & Harnesses

- [**UI-TARS Desktop**](https://github.com/bytedance/UI-TARS-desktop) — ByteDance's open-source multimodal AI agent desktop stack connecting GUI models, MCP tools, and local/remote execution (`~40k ★`).
- [**Cua (trycua/cua)**](https://github.com/trycua/cua) — Open-source Computer-Use 2.0 stack with cross-OS drivers, lightweight macOS/Linux sandboxes, and evaluation benchmarks (`~36k ★`).
- [**Vercel Agent Desktop**](https://github.com/vercel-labs/agent-desktop) — Minimal, agent-friendly computer-use CLI from Vercel Labs (`~29k ★`).
- [**Screenpipe**](https://github.com/screenpipe/screenpipe) — Local-first continuous screen & audio recorder that discovers and automates recurring desktop workflows (`~23k ★`).
- [**Agent S (simular-ai/Agent-S)**](https://github.com/simular-ai/Agent-S) — Open-source generalist computer-use agent framework (Agent S / S2 / S3) with hierarchical planning and experience grounding (`~13k ★`).
- [**Microsoft FreeHand**](https://github.com/microsoft/FreeHand) — "Bitter lesson" agent harness from Microsoft Research removing brittle preset workflows for frontier models (`~12k ★`). [Project Page](https://microsoft.github.io/FreeHand/)
- [**Self-Operating Computer**](https://github.com/OthersideAI/self-operating-computer) — Pioneering open-source multimodal framework enabling vision LLMs to control desktop screens (`~10k ★`).
- [**Microsoft UFO³**](https://github.com/microsoft/UFO) — UI-focused agent galaxy deeply integrated with Windows UI Automation (UIA) and Office applications (`~10k ★`).
- [**LobsterAI**](https://github.com/netease-youdao/LobsterAI) — Open-source local-first desktop AI agent supporting native Office editing, browser, and computer control (`~6.7k ★`).
- [**autoMate**](https://github.com/yuruotong1/autoMate) — Local GUI automation assistant combining Computer Use Agents with OmniParser (`~4k ★`).
- [**TuriX-CUA**](https://github.com/TurixAI/TuriX-CUA) — Desktop computer-use agent framework and recipes (`~3.2k ★`).
- [**E2B Open Computer Use**](https://github.com/e2b-dev/open-computer-use) — Reference open-source CUA powered by open models and E2B Desktop Sandbox (`~2.4k ★`).
- [**browser-use / macOS-use**](https://github.com/browser-use/macOS-use) — Makes native macOS applications accessible to AI agents via accessibility APIs (`~2k ★`).
- [**AMAP-ML LongHorizon-Harness**](https://github.com/AMAP-ML/LongHorizon-Harness) — Long-horizon computer-use harness running agents across desktop apps and CLI over extended trajectories (`~1.9k ★`).

---

## Open-Weight GUI & Vision-Action Models

- [**UI-TARS**](https://github.com/bytedance/UI-TARS) — ByteDance's native end-to-end GUI agent model family for desktop, web, and mobile grounding & reasoning (`~11.7k ★`).
- [**Microsoft Fara (Fara 1.5)**](https://github.com/microsoft/fara) — Microsoft's frontier open computer-use agent model family (`~6.3k ★`).
- [**Qwen-UI-Agent / Qwen3.8**](https://arxiv.org/html/2607.28227) — Hybrid GUI + CLI computer-use models with strong OSWorld-Verified (~79.5%–86.1%) and 4K ScreenSpot-Pro (~81.5%) accuracy.
- [**ShowUI**](https://github.com/showlab/ShowUI) — CVPR 2025 open-source vision-language-action (VLA) model for GUI agents and visual token selection (`~1.9k ★`).
- [**UI-Venus**](https://github.com/inclusionAI/UI-Venus) — General-purpose foundation GUI agent spanning mobile, web, and desktop OSes (`~1.1k ★`).
- [**OS-Atlas**](https://github.com/OS-Copilot/OS-Atlas) — Foundation action model and cross-platform GUI grounding corpus for generalist desktop agents.
- **Holo3-35B-A3B (H Company)** — Open-weight MoE computer-use specialist achieving ~82.6% on OSWorld-Verified.

---

## Screen Parsing, Protocols & Non-Intrusive Drivers

- [**Microsoft OmniParser**](https://github.com/microsoft/OmniParser) — Pure-vision screen parsing tool turning raw screenshots into structured interactive bounding boxes and icon descriptions (`~25.7k ★`).
- [**amontlabs / lcu**](https://github.com/amontlabs/lcu) — Decoupled Codex-style macOS computer-use driver enabling background app control inside any harness without hijacking the user's cursor (`~2.6k ★`).
- [**Computer Use Protocol (CUP)**](https://github.com/computeruseprotocol) — Compact semantic accessibility-tree protocol compressing raw OS A11y JSON by 95%+ for millisecond agent perception.

---

## OS Sandboxes & Virtualization Infrastructure

- [**E2B**](https://github.com/e2b-dev/E2B) & [**E2B Desktop**](https://github.com/e2b-dev/desktop) — Fast Firecracker microVM sandboxes with isolated Linux graphical desktops for scalable RL and production agents (`~15.3k ★`).
- [**OpenAI Tart (formerly Cirrus Tart)**](https://github.com/openai/tart) — Lightweight macOS and Linux VMs on Apple Silicon using Apple Virtualization Framework (`~8.3k ★`).
- [**Cua Lume / Sandboxes**](https://github.com/trycua/cua) — Apple Silicon macOS & Linux VM runner purpose-built for computer-use agents and avoiding host TCC permission locks.

---

## Mobile & Cross-Platform GUI Agents

- [**Open-AutoGLM (Zhipu / Z.ai)**](https://github.com/zai-org/Open-AutoGLM) — Open phone agent model & framework for autonomous mobile task execution (`~26.8k ★`).
- [**Mobile-Agent (X-PLUG)**](https://github.com/X-PLUG/MobileAgent) — Multi-generation open mobile GUI agent family with visual perception and self-evolution (`~9.4k ★`).

---

## Benchmarks & Leaderboards

- [**OSWorld / OSWorld-Verified / OSWorld 2.0**](https://github.com/xlang-ai/OSWorld) — The flagship real-OS benchmark suite (Ubuntu, Windows, macOS). While OSWorld-Verified (369 short tasks) is saturated at 85%–90%+, **OSWorld 2.0** (108 multi-app, ~318-step long-horizon tasks) still sees <50% full binary completion. [Homepage](http://osworld-v1.xlang.ai/) · [BenchLM Verified](https://benchlm.ai/benchmarks/osworld-verified) · [OSWorld 2.0 Analysis](https://presenc.ai/research/osworld-computer-use-leaderboard-2026)
- [**ScreenSpot-Pro Grounding Leaderboard**](https://gui-agent.github.io/grounding-leaderboard/) — High-resolution (4K) professional software GUI element grounding benchmark (CAD, IDEs, creative suites).

---

## Papers & Engineering Deep Dives

- **OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments** (NeurIPS 2024) — [GitHub](https://github.com/xlang-ai/OSWorld)
- **Qwen-UI-Agent: Hybrid GUI + CLI Computer-Use Technical Report** (2026) — [arXiv:2607.28227](https://arxiv.org/html/2607.28227)
- **Microsoft FreeHand Papers** (Dec 2026) — [arXiv:2612.02442](https://arxiv.org/abs/2612.02442) · [arXiv:2612.05657](https://arxiv.org/abs/2612.05657)
- **TickCUA: A Real-Time Computer-Use Agent with 0.2M Parameters** (Dec 2026) — A small visual policy remembers a brief job alert and clicks the matching report after sorting. [arXiv:2612.44286](https://arxiv.org/abs/2612.44286) · [Demo](https://sunggukcha.github.io/tickcua/)
- **Computer Use That Doesn't Take Over Your Mac** — Engineering breakdown of virtual displays and background event routing on macOS. [Blog](https://huytieu.com/blog/computer-use-that-doesnt-take-over-your-mac/)

---

## Related Awesome Lists

- [Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive) — OpenAI Skydive & open-source real-time voice + video-streaming desktop agents.
- [Awesome-Decision-Models](https://github.com/sleep2agi/Awesome-Decision-Models) — System One / Decision Models, single-pass calibrated APIs, open-weight routers & tabular predictors.
- [Awesome-Voice-AI](https://github.com/sleep2agi/Awesome-Voice-AI) — Ultra-low-latency TTS, voice cloning, real-time voice agents, streaming ASR & omni audio models.
- [Awesome-Browser-Use](https://github.com/sleep2agi/Awesome-Browser-Use) — Browser-Use agents, MCP/CLI browser drivers, headless/stealth infra & web extraction engines.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, **Sleep2AGI** and contributors have waived all copyright and related rights to this work.
