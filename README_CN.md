# whoami-skill

[English](README.md) | [中文](README_CN.md)

一个支持**联网自动更新 + 离线回退**的**当前会话模型指纹自测** skill，适用于 omp 及兼容的编程代理。

它测的是**本对话当前轮直接生成数字的主模型**，用于自检当前实际响应的模型或排查会话中途是否疑似换模；**不用于**指定中转站跑分。

## 特性

- **参考库自动更新**：调用 `lmfpd-sdk` 原生的 `loadDetector()`，默认从 `lm.ikale.io/data/` 和 `cdn.jsdmirror.com/npm/lmfpd-data@latest/` 拉取并缓存 Dubias 最新参考库（24 小时 TTL 后台静默刷新）。
- **离线自动回退**：内置 `lmfpd-sdk`（`vendor/lmfpd-sdk`）和本地参考库快照（`data/`）；断网或上游 schema 不兼容时自动回退到本地快照。
- **不调用其他模型**：生成 3 道数字选择题目，由当前主模型直接作答，并在本地完成评分。
- **内置快照覆盖 83 个参考模型 / 16 个家族**（`built_at: 2026-12-17T10:18:43.421Z`）：
  `Amazon Ergo`、`Claude`、`DeepSeek`、`GLM`、`GPT`、`Gemini`、`Grok`、`Hunyuan`、`Kimi`、`MiMo`、`MiniMax`、`Muse`、`Qwen`、`SWE`、`Seed`、`Step`。

## 环境要求

- 支持持久 JS `eval` 的代理环境（如 `omp`）。
- 运行时满足 `lmfpd-sdk` 要求：`node >= 22` 或 `bun >= 1.4.4`。

## 安装

克隆到 omp skills 目录：

```bash
git clone https://github.com/aixinjueluolaoba/whoami-skill.git ~/.omp/agent/skills/whoami
```

> `SKILL.md` 默认从 `${process.env.HOME}/.omp/agent/skills/whoami` 加载内置资源，请保持目录名为 `whoami`（或自行修改 `SKILL.md` 中的 `root` 路径）。

## 使用方法

在当前对话中让代理调用 `whoami` skill 即可（例如：「跑一下 whoami」或「测一下当前对话的模型」）。

执行流程：

1. **加载检测器并取题**：在持久 JS `eval` 中调用 `sdk.loadDetector()`（24h TTL 自动更新缓存，失败时自动回退本地 `data/`），生成 3 道题目。
2. **作答**：由当前主模型按题序直接独立选数（禁止调用子代理、复制上下文、用程序生成或修整数字、或挑最好的一轮）。
3. **本地评分**：调用 `detector.analyze(samples, { strict: true })`，仅报告：
   - 首选型号
   - Dubias 置信度
   - 参考库来源（`online-cache` / `local-fallback`）与构建时间（`builtAt`）
   - 与本对话上次有效结果的差异（若有）

若评分返回 `not_model` 或 `unscorable`，则标为未判定并说明原因。

## 目录结构

```text
whoami/
├── SKILL.md                  # Skill 指令
├── data/
│   ├── shared_detector.bin   # 离线检测器权重（约 12 MB）
│   └── unified_bank.json     # 模型元数据与 schema（83 个模型）
└── vendor/
    └── lmfpd-sdk/            # 内置 lmfpd-sdk v0.3.0（MIT）
        ├── LICENSE
        ├── index.js
        └── package.json
```

## 注意事项

- 本次匹配**不能**证明全程未换模，也不能证明推理强度或身份真实性。
- 首选型号变化仅提示需要复核。

## 致谢与许可

- 内置 SDK：[`lmfpd-sdk`](https://github.com/Ikaleio/dubias) v0.3.0（`https://lm.ikale.io`），MIT License，Copyright (c) 2026 xqy2006，详见 [`vendor/lmfpd-sdk/LICENSE`](vendor/lmfpd-sdk/LICENSE)。
- 离线参考库（`data/`）：Dubias 离线指纹参考库（`schema: lmfpd-data-v1`，`detector_schema: shared-detector-v2`）。
