# whoami-skill

[English](README.md) | [中文](README_CN.md)

一个完全本地、自包含的**当前会话模型指纹自测** skill，适用于 omp 及兼容的编程代理。

它测的是**本对话当前轮直接生成数字的主模型**，用于自检当前实际响应的模型或排查会话中途是否疑似换模；**不用于**指定中转站跑分。

## 特性

- **完全离线、自包含**：内置 `lmfpd-sdk`（`vendor/lmfpd-sdk`）和 Dubias 离线参考库（`data/`），不访问任何外部服务。
- **不调用其他模型**：生成 3 道数字选择题目，由当前主模型直接作答，并在本地完成评分。
- **覆盖 83 个参考模型 / 16 个家族**（`built_at: 2026-12-17T10:18:43.421Z`）：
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

1. **取题**：在持久 JS `eval` 中通过 `vendor/lmfpd-sdk` 和 `data/` 生成 3 道题目。
2. **作答**：由当前主模型按题序直接独立选数（禁止调用子代理、复制上下文、用程序生成或修整数字、或挑最好的一轮）。
3. **本地评分**：调用 `detector.analyze(samples, { strict: true })`，仅报告：
   - 首选型号
   - Dubias 置信度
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
