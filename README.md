# Hey, I'm Duckets 👋

Stay-at-home builder in Ohio working on **local-first AI** — personal agents that run on my own machines, not in someone else's cloud.

I build with Hermes Agent, LM Studio, and a small fleet of local models. Most of what I make is open source so other people running local AI at home can use it too.

- 🤖 **Agents** — Hermes plugins, agent-to-agent messaging, persistent memory / RAG
- 🌱 **Grow tech** — computer-vision plant diagnosis and grow monitoring with CannaAI
- ⚡ **Local inference** — making big models run fast on consumer hardware
- ⛏️ **Mining tooling** — Hive OS dashboards, profit switching, and fleet controls

---

## My projects

> GitHub only lets you pin 6 repos — so here's the full tour. Everything in this section is my own work.

### Agents & the Hermes ecosystem

| Project | What it is |
|---|---|
| [hermes-relay](https://github.com/Franzferdinan51/hermes-relay) | Decentralized agent-to-agent messaging for Hermes — local accounts, mutual-add contacts, end-to-end encrypted, no central server |
| [duckbot-rag-memory](https://github.com/Franzferdinan51/duckbot-rag-memory) | Persistent RAG + memory system for OpenClaw and Hermes Agent — CoALA 4-tier, hybrid retrieval, pluggable embeddings |
| [hermes-unsloth-plugin](https://github.com/Franzferdinan51/hermes-unsloth-plugin) | Unsloth Studio for Hermes — the whole tuning/training workflow in your agent's hands: models, datasets, runs, checkpoints and exports |
| [comfyui-hermes](https://github.com/Franzferdinan51/comfyui-hermes) | Real ComfyUI tools for Hermes Agent — image and video generation on the Mac Studio |
| [HermesCompanionApp](https://github.com/Franzferdinan51/HermesCompanionApp) | Your phone as a Hermes gadget — pairing, chat, voice and device actions |
| [MuseCompanionApp](https://github.com/Franzferdinan51/MuseCompanionApp) | Your phone as a Muse gadget — pairing, chat, voice, camera vision and device actions (Android) |
| [SystemOne](https://github.com/Franzferdinan51/SystemOne) | Open typed-decision layer — choice, score and yes/no decisions with calibrated probabilities, in one batched call |
| [systemone-d1-hermes](https://github.com/Franzferdinan51/systemone-d1-hermes) | SystemOne decision gates for Hermes Agent, powered by local Liquid AI d1 models |
| [swarm-orchestration](https://github.com/Franzferdinan51/swarm-orchestration) | Multi-agent swarm architecture — roster, doctrine, lane tooling, and the Swarm Watch tree UI |
| [brain-3d](https://github.com/Franzferdinan51/brain-3d) | Read-only 3D visualizer for duckbot-rag-memory — renders chunks and entities in 3D |
| [Duckets-Hermes-Skills](https://github.com/Franzferdinan51/Duckets-Hermes-Skills) | Public mirror of my Hermes skills |
| [HermesDesktopBuddy](https://github.com/Franzferdinan51/HermesDesktopBuddy) | Android companion app for Hermes |
| [MuseDesktopCompanion](https://github.com/Franzferdinan51/MuseDesktopCompanion) | The Muse companion idea on the desktop (Mac) |
| [muse-gadget-206](https://github.com/Franzferdinan51/muse-gadget-206) | Muse gadget firmware port for the Waveshare ESP32-S3-Touch-AMOLED-2.06 |

### Grow tech

| Project | What it is |
|---|---|
| [CannaAI](https://github.com/Franzferdinan51/CannaAI) | AI cannabis grow assistant — computer-vision plant diagnosis, grow journaling, tent monitoring, and breeding tools |
| [ACI-CannaAI-System](https://github.com/Franzferdinan51/ACI-CannaAI-System) | Complete AC Infinity automation system — controllers, cameras, a live data feed, and AI-agent access for a grow room |
| [Canopy](https://github.com/Franzferdinan51/Canopy) | My grow and usage inventory |
| [CannaAI-App](https://github.com/Franzferdinan51/CannaAI-App) | ⚠️ **Deprecated** — phone app based on CannaAI, superseded by [CannaAI](https://github.com/Franzferdinan51/CannaAI) |
| [CannaAI-Android](https://github.com/Franzferdinan51/CannaAI-Android) | ⚠️ **Deprecated** — CannaAI, but for Android, superseded by [CannaAI](https://github.com/Franzferdinan51/CannaAI) |
| [CannaAI-Web-Version](https://github.com/Franzferdinan51/CannaAI-Web-Version) | ⚠️ **Deprecated** — CannaAI variant for the web, superseded by [CannaAI](https://github.com/Franzferdinan51/CannaAI) |
| [CannaAI-ChatGPT-Plugin](https://github.com/Franzferdinan51/CannaAI-ChatGPT-Plugin) | ⚠️ **Deprecated** — CannaAI as a ChatGPT plugin, superseded by [CannaAI](https://github.com/Franzferdinan51/CannaAI) |

### Mining & Hive OS

| Project | What it is |
|---|---|
| [hiveos-cli-mcp](https://github.com/Franzferdinan51/hiveos-cli-mcp) | CLI (`hive`) and MCP server (`hive-mcp`) for the Hive OS API + SSH rig layer |
| [hermes-hiveos](https://github.com/Franzferdinan51/hermes-hiveos) | Hive OS fleet dashboard, agent tools and settings page for Hermes Agent |
| [hermes-hiveswitch](https://github.com/Franzferdinan51/hermes-hiveswitch) | Hermes plugin — fleet-level window into hiveswitch rigs |

### Local inference, training & tooling

| Project | What it is |
|---|---|
| [small-model-training-system](https://github.com/Franzferdinan51/small-model-training-system) | Failure-driven training system for small domain models — dataset building, LoRA discipline, benching, and a failure ledger |
| [lmstudio-cachefix](https://github.com/Franzferdinan51/lmstudio-cachefix) | Fix for LM Studio's MLX prompt cache silently never saving |
| [AIShield](https://github.com/Franzferdinan51/AIShield) | CVE Now + CISA KEV + OSV scanner/patcher with a local LM Studio reasoning layer |
| [qwenputer-linux](https://github.com/Franzferdinan51/qwenputer-linux) | Qwenputer enhanced — a Linux-capable RV32IMA machine around Qwen3.5-4B weights; boots nommu Linux |
| [qwenputer-doom](https://github.com/Franzferdinan51/qwenputer-doom) | Doom ported to the Qwenputer — the game running on the RV32 CPU compiled into Qwen3.5-4B's weights: the port, machine sizing, and verification harness |
| [ornith-computer](https://github.com/Franzferdinan51/ornith-computer) | The Qwenputer idea, but for the Ornith model |

### 3D, games & DuckTown

| Project | What it is |
|---|---|
| [sceneforge](https://github.com/Franzferdinan51/sceneforge) | Text or image in, explorable Gaussian splat scene out — local app for Apple Silicon |
| [fivem-companion-mcp](https://github.com/Franzferdinan51/fivem-companion-mcp) | Let an AI agent live in your FiveM server — MCP server + resource giving an agent a companion body and perception |
| [ducktown-fsd](https://github.com/Franzferdinan51/ducktown-fsd) | FiveM self-driving system for the DuckTown server |
| [MinecraftAI](https://github.com/Franzferdinan51/MinecraftAI) | DuckBot leads a team of HermesCraft agents playing Minecraft on a local server |

---

## Forks & adaptations I've built on

> Not mine originally — credit to the upstream authors. These are forks (or, for grok-local and the Inkling skill, copies adapted in place — GitHub doesn't flag those as forks) where I've shipped my own changes on top.

| Project | Fork of | My changes |
|---|---|---|
| [hiveswitch](https://github.com/Franzferdinan51/hiveswitch) | [Niko-F/hiveswitch](https://github.com/Niko-F/hiveswitch) | v1.2.0 — agent control plane, dev fee off by default, self-update pointed at the fork |
| [project-maya](https://github.com/Franzferdinan51/project-maya) | [mw00/project-maya](https://github.com/mw00/project-maya) | Extensive local work — Metal engines for MiniMax / GLM / Qwen, speed branches, upstream merges ported in |
| [minimax-code](https://github.com/Franzferdinan51/minimax-code) | [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) | The `local/offline-first` branch — made it local-first, including recovering tool calls a model emits as JSON text |
| [splash-converter](https://github.com/Franzferdinan51/splash-converter) | [publicExcess/splash-converter](https://github.com/publicExcess/splash-converter) | Brought the fork current with Splash 1.6, added the Inkling-2-Mini family + field notes |
| [local-grok-cli](https://github.com/Franzferdinan51/local-grok-cli) | SpaceXAI's Grok Build CLI | grok-local — the offline-first version: no xAI login / telemetry, inference defaults to local models in LM Studio |
| [finetune-inkling-2-mini](https://github.com/Franzferdinan51/finetune-inkling-2-mini) | Migel Tissera's finetune-inkling-2-small skill | Adapted the Inkling 2 Small recipe for Inkling 2 Mini on Tinker, then serving in LM Studio |
| [ac-infinity-mcp](https://github.com/Franzferdinan51/ac-infinity-mcp) | [ober37/ac-infinity-mcp](https://github.com/ober37/ac-infinity-mcp) | MCP server for AC Infinity grow controllers — my Phase 2 tools, bug fixes, and timeout handling on top |

---

## My pinned 6

**CannaAI**, **duckbot-rag-memory**, **local-grok-cli**, **MuseCompanionApp**, **ACI-CannaAI-System**, and **minimax-code** (local-grok-cli and minimax-code are the forks/adaptations above; the other four are mine). Everything above is the stuff that didn't fit in the pin box.

## Stats

![Duckets' GitHub stats](https://github-readme-stats.vercel.app/api?username=Franzferdinan51&show_icons=true&theme=transparent)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Franzferdinan51&layout=compact&theme=transparent)

---

*Local first. Open source where I can. Built at home, on my own hardware.*
