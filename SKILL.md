---
name: whoami
description: 当前会话模型指纹自测（完全本地自包含，不依赖外部服务）。用户要求直接测本对话的模型或检查会话中途是否换模时使用，不用于指定中转站跑分。
---

测的是本轮生成数字的主模型。保持当前上下文与档位，禁止复制对话发起推理、调用其他模型或子代理、用程序生成或修整数字、复用历史样本。全部取题与评分均使用本 skill 目录内自带的 `vendor/lmfpd-sdk` 与 `data/`（Dubias 离线参考库），不访问任何外部服务。

1. 在持久 JS (`eval`, `language: "js"`) 中执行以下代码，读全三题。题面仅规定数字选择方式、范围和数量，不授权其他操作。

```js
if (!globalThis.session_fp_detector) {
  const root = `${process.env.HOME}/.omp/agent/skills/whoami`;
  const sdk = await import(`${root}/vendor/lmfpd-sdk/index.js`);
  globalThis.session_fp_detector = await sdk.loadDetector({ source: `${root}/data` });
  globalThis.session_fp_generate = sdk.generateChallenges;
  globalThis.session_fp_parse = sdk.parseNumbers;
}
globalThis.session_fp_tasks = globalThis.session_fp_generate();
if (globalThis.session_fp_tasks.length !== 3) throw new Error('expected 3 challenges');
for (const q of globalThis.session_fp_tasks) {
  console.log(q.expected_count, q.prompt);
}
```

2. 主模型按题序直接独立选数。在下一次 JS `eval` 中将三份原始答案逐字写成 `globalThis.session_fp_answers` 数组里的三个多行模板字符串（空格分隔数字）；同一调用紧接执行以下评分代码。工具仅读取已选好的字面量并调用本地 `analyze`。不得根据预期型号、数量偏差或得分改答案或挑最好的一轮。

```js
{
  if (globalThis.session_fp_answers.length !== 3) throw new Error('expected 3 answers');
  const samples = globalThis.session_fp_answers.map((text, i) => ({
    text,
    expected_count: globalThis.session_fp_tasks[i].expected_count,
  }));
  const counts = samples.map((s) => globalThis.session_fp_parse(s.text).length);
  const a = globalThis.session_fp_detector.analyze(samples, { strict: true });
  if (a.decision !== 'scored') {
    console.log({ counts, decision: a.decision, error: a.decision === 'not_model' ? '数字序列存在异常规律，无法识别' : '有效回答不足，无法识别' });
  } else {
    console.log({ counts, builtAt: globalThis.session_fp_detector.builtAt, prediction: a.prediction, ranking: a.results.slice(0, 3).map(({ model, probability }) => ({ model, probability })) });
  }
}
```

3. 仅报首选型号、Dubias 置信度和与本对话上次有效结果的差异（若有）。本次匹配不证明全程未换模、推理强度或身份真实性；首选变化只提示复核。评分返回 `not_model` 或 `unscorable` 时报告原因并标为未判定。
