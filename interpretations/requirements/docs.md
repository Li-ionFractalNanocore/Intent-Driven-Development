# 文档需求
| 编号 | 要求 |
| --- | --- |
| D-1 | 生成中文版 `README.md`，作为 README 的最终版本。 |
| D-2 | 生成英文版 `README.en.md`。 |
| D-3 | 两个语言版本互相用链接跳转。 |
| D-4 | README 的原型是 `res/README-proto.md`，它是 README 的必要成分，完整加入 `README.md`：原型的全部文字、章节、表格、引用和图表都在，不删减（意图）。排版由 Agent 决定（意图）。逐字保留原型措辞、不改写不修正，是 Agent 的决定：“完整加入”最稳妥的读法是原文本身。 |
| D-5 | `README.md` 在原型内容之后增加安装说明和简单的使用方法；安装建议通过 `npx skills`（意图）。 |
| D-6 | `README.en.md` 是 `README.md` 的忠实英文翻译，章节、段落、表格和图表一一对应，不增删内容，包括安装与使用一节。 |
| D-7 | 原型变化后，`README.md` 和 `README.en.md` 随之更新，保持 D-4 至 D-6、D-8。 |
| D-8 | README 的最后加一段 LICENSE 说明（意图）。英文版按 D-6 对应翻译。 |
`/reconcile-impl` 生成 `README.md` 时直接读取 `res/README-proto.md` 作为素材。意图允许两级调谐读取 `res/` 中的外部文件（S-6）；选择读原文而不是在诠释里另存一份，是 Agent 的决定：原型要完整加入，原文本身最可靠。这里的原型只作为文档素材使用，`/reconcile-impl` 不需要把它当作意图来核对。原型讲述的理念同时已在 [IDD 理念](concept.md) 中完整讲述。
## 排版（Agent 的决定）
意图把排版交给 Agent。当前选择沿用现有 README，让读者已经熟悉的样子不变：
- 一级标题下方是语言切换链接，格式为当前语言加粗、另一种语言为链接：中文版写 `**简体中文** | [English](./README.en.md)`，英文版写 `[简体中文](./README.md) | **English**`。
- 其后按原型原样排列原型内容。
- 原型内容之后是二级标题“安装与使用”（英文版 “Installation and usage”）。
- 最后是二级标题“许可证”（英文版 “License”），见下方 LICENSE 说明一节。
## 安装与使用一节（Agent 的决定）
内容依据 [Skill 需求](skills.md) 和 [Skill 设计](../design/skills.md)，保持简短：
- **安装**：给出 `npx skills add Li-ionFractalNanocore/Intent-Driven-Development`，安装到当前项目；加 `-g` 安装到用户全局。注明需要 Node.js（`npx skills` 要求 22.20 或更高版本），以及它支持 Claude Code、Codex 等多种 Agent。
- **使用**：按一轮开发的顺序列出四步：用 `/add-intent` 写下意图并提交（还没想清楚时可以用 `/imagine` 引导想象），运行 `/reconcile-intp`，运行 `/reconcile-impl`，体验产品后再写新意图；`/idd-help` 随时解释流程。另用一句话介绍三个架构 skill：诠释臃肿时用 `/distill`，诠释描述的架构需要优化时用 `/refactor`，诠释结构乱了时用 `/tidy`，三者只改诠释。注明不同 Agent 的调用写法不同，例如 Codex 中写 `$add-intent`。
- **默认位置**：一句话说明 `intents/`、`interpretations/` 和两处基线的默认位置，意图可以覆盖。
## LICENSE 说明（Agent 的决定）
意图只要求在 README 最后加 LICENSE 的说明，写法是 Agent 的决定：一句话写明许可证名称并链接到根目录的 `LICENSE` 文件。当前 `LICENSE` 是 MIT 许可证，所以：
- 中文版：`本项目采用 MIT 许可证，详见 [LICENSE](./LICENSE)。`
- 英文版：`This project is licensed under the MIT License. See [LICENSE](./LICENSE).`

`LICENSE` 文件本身仍不在 IDD 管理范围（见 [仓库布局](../design/layout.md)）：README 只描述它，两级调谐不生成、不修改它。许可证名称是本轮读 `LICENSE` 得到的；创作者更换许可证时，需要在诠释中更新这一名称。
## 验收用例
| 编号 | 场景 | 预期 |
| --- | --- | --- |
| A-D1 | 把 `README.md` 去掉语言切换行，再截掉从“安装与使用”标题开始的部分，与 `res/README-proto.md` 做 diff，忽略空行差异 | 没有差异。（检验 D-4 和当前排版；排版改变时按新排版调整本用例。） |
| A-D2 | 打开 `README.md` | 一级标题下有指向 `README.en.md` 的链接。 |
| A-D3 | 打开 `README.en.md` | 英文；一级标题下有指向 `README.md` 的链接；章节、段落、表格和图表与 `README.md` 一一对应，包括安装与使用一节。 |
| A-D4 | 点击两个版本中的语言切换链接 | 都能跳到另一个版本。 |
| A-D5 | 阅读 `README.md` 末尾 | 原型内容之后有“安装与使用”一节，给出 `npx skills add Li-ionFractalNanocore/Intent-Driven-Development`，并按顺序列出 `/add-intent`、`/reconcile-intp`、`/reconcile-impl`、体验四步，第一步提到 `/imagine`，并提到 `/idd-help`、`/distill`、`/refactor`、`/tidy` 和 Codex 的 `$` 写法。 |
| A-D6 | 在一个空项目中执行 README 给出的安装命令 | 能安装八个 skill。 |
| A-D7 | 阅读 `README.md` 和 `README.en.md` 末尾 | 最后一节分别是“许可证”和 “License”，写明 MIT 许可证并链接到 `./LICENSE`，链接可以打开；其后没有其他内容。 |
