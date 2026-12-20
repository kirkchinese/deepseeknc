# DeepSeekNC-1.0 — DeepSeek License Agreement 的 No-Claude 变体

> 在 **DeepSeek License Agreement 1.0**（2023-10-23，DeepSeek 自建的 OpenRAIL 系许可）原文上做最小修改。
> **非 DeepSeek 官方发布**，也不改变任何现有 DeepSeek 模型的授权。只有版权人才能把它用于自己的模型。

## 先回答：DeepSeek 是用 OpenRAIL 开源的？

**现在不是了。**

- DeepSeek-V2 / V3 时期：代码是 MIT，**模型权重**用自建的 **DeepSeek License Agreement**；DeepSeek 官方 FAQ 说它是在 **OpenRAIL 基础上修改**的（带 use-based restrictions、必须随衍生模型保留）。
- 2025-01 **DeepSeek-R1** 发布时，DeepSeek 把“包括模型权重”在内的整个开源仓库统一改成 **MIT**，并说非标准 OpenRAIL 式许可反而增加理解成本。
- 之后 **DeepSeek-V3.2、V4、V4.1-Flash** 的模型卡也都写 **MIT**。

所以：**OpenRAIL 是 DeepSeek 早期模型许可的底子；今天 DeepSeek 的开源权重是 MIT。** 要给今天的 DeepSeek 权重出“无 Claude”版，用 MITNC-1.0 就够了（The Shop 已经做了），不必另起炉灶。`DeepSeekNC-1.0` 补的是老的 **DeepSeek License Agreement 这条线**。

来源：
- [DeepSeek License FAQ](https://deepseeklicense.github.io/index-CN.html) — “模型适用的自建许可证则是在OpenRAIL许可证基础上修改形成的”
- [DeepSeek-R1 发布](https://deepseek.com/news/deepseek-r1/) — “模型开源 License 统一使用 MIT”
- [DeepSeek-V3 LICENSE-MODEL](https://github.com/deepseek-ai/DeepSeek-V3/blob/main/LICENSE-MODEL) — 本变体所基于的原文
- [DeepSeek-V4 model card](https://fe-static.deepseek.com/chat/transparency/deepseek-V4-model-card-EN.pdf) / [DeepSeek-V4.1-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash) — 权重 MIT

## 改了什么（最小 diff）

没有重写。原协议的 **§1–§14 与 Attachment A 原样保留**，只加了 5 处：

1. 标题改为 `NO-CLAUDE VARIANT (DeepSeekNC-1.0)`，加一段“社区变体、非官方”声明；
2. §1 增加三个定义：**Claude**、**Claude-Related Use**、**Anthropic**；
3. Section III 开头加一句：Attachment B 是本协议的附加条件；
4. §5 的 “Attachment A are considered Use-based restrictions” 改为 “**Attachment A and Attachment B**”；
5. 文末新增 **Attachment B — No-Claude Restriction**：
   - Anthropic 及其关联方拿不到任何授权；
   - **任何被许可人**不得把 Model / Derivatives / Complementary Material 用于 Claude-Related Use（含 Claude、Claude Code、Claude API、蒸馏、云转售、代理、零留存中转、Claude Code 里跑别家模型）；
   - 作为 use-based restriction，按原文 §4(a) 必须随 Distribution / 衍生模型流下去；
   - 违反时终止；非故意违约在书面通知后 30 天内可补正（明知/故意/重复不适用）。

完整 diff：见 [`CHANGES.diff`](./CHANGES.diff)。

## 怎么用

- 这份变体只对**拥有模型权利的人**有意义（DeepSeek 自己，或拿同一份模板发模型的作者）。它**不能**追溯改掉 DeepSeek 已发布权重的许可。
- 想用就整份用 [`LICENSE`](./LICENSE)；若你是别的版权人，按原来的办法把 “DeepSeek” 换成自己或机构名，并保留原协议出处与版权声明。
- 它不是 OSI 开源许可（点名排除 + 使用限制必然不符合 OSD §5）；不是法律意见。
- 与 [`ClaudeNC-1.0`](https://github.com/kirkchinese/claudenc) 互补：ClaudeNC 是不绑基座的通用文本；DeepSeekNC 是“借 DeepSeek 原许可的壳，只补 No-Claude 这一刀”。通用 OpenRAIL-M 版本见 [`OpenRAIL-NC-1.0`](https://github.com/kirkchinese/openrail-nc)。
