# whoami-skill

[English](README.md) | [中文](README_CN.md)

A completely local, self-contained **session model fingerprint self-test** skill for omp and compatible coding agents.

It tests the primary model generating replies in the **current conversation**—useful for checking which model is actually responding or spotting a possible mid-session model swap. It is **not** a proxy/relay benchmark tool.

## Highlights

- **100% offline & self-contained**: bundles `lmfpd-sdk` (`vendor/lmfpd-sdk`) and the Dubias offline reference bank (`data/`). No external network requests are made.
- **No external model calls**: generates 3 number-selection challenges, asks the active main model to answer directly, and scores the raw outputs locally.
- **83 reference models / 16 families** (`built_at: 2026-12-17T10:18:43.421Z`):
  `Amazon Ergo`, `Claude`, `DeepSeek`, `GLM`, `GPT`, `Gemini`, `Grok`, `Hunyuan`, `Kimi`, `MiMo`, `MiniMax`, `Muse`, `Qwen`, `SWE`, `Seed`, `Step`.

## Requirements

- An agent harness with persistent JavaScript `eval` support (e.g., `omp`).
- Runtime matching `lmfpd-sdk` engines: `node >= 22` or `bun >= 1.4.4`.

## Installation

Clone into your omp skills directory:

```bash
git clone https://github.com/aixinjueluolaoba/whoami-skill.git ~/.omp/agent/skills/whoami
```

> `SKILL.md` resolves bundled assets from `${process.env.HOME}/.omp/agent/skills/whoami`, so keep the folder named `whoami` (or update the `root` path in `SKILL.md`).

## Usage

Ask the agent in the current session to run the `whoami` skill (for example, "run whoami" or "测一下当前对话是什么模型").

Under the hood, the skill performs 3 steps:

1. **Generate 3 challenges** in persistent JS `eval` using `vendor/lmfpd-sdk` and `data/`.
2. **Collect raw model outputs** directly from the active main model (no subagents, no copying context, no programmatic number generation, no cherry-picking).
3. **Score locally** with `detector.analyze(samples, { strict: true })` and report:
   - Top predicted model
   - Dubias confidence
   - Difference from the previous valid result in this session (if any)

If scoring returns `not_model` or `unscorable`, the result is reported as undetermined with the reason.

## Repository Structure

```text
whoami/
├── SKILL.md                  # Skill instructions
├── data/
│   ├── shared_detector.bin   # Offline detector weights (~12 MB)
│   └── unified_bank.json     # Model metadata & schema (83 models)
└── vendor/
    └── lmfpd-sdk/            # Bundled lmfpd-sdk v0.3.0 (MIT)
        ├── LICENSE
        ├── index.js
        └── package.json
```

## Caveats

- A fingerprint match does **not** prove the entire session never swapped models, nor does it verify reasoning effort or true model identity.
- A change in the top prediction only signals that the session should be re-checked.

## Attribution & License

- Bundled SDK: [`lmfpd-sdk`](https://github.com/Ikaleio/dubias) v0.3.0 (`https://lm.ikale.io`) — MIT License, Copyright (c) 2026 xqy2006. See [`vendor/lmfpd-sdk/LICENSE`](vendor/lmfpd-sdk/LICENSE).
- Reference data (`data/`): Dubias offline fingerprint bank (`schema: lmfpd-data-v1`, `detector_schema: shared-detector-v2`).
