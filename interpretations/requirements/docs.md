# 文档需求

| 编号 | 要求 |
| --- | --- |
| D-1 | 生成中文版 `README.md`，作为 README 的最终版本。 |
| D-2 | 生成英文版 `README.en.md`。 |
| D-3 | 两个语言版本互相用链接跳转。 |
| D-4 | README 的原型是 `res/README-proto.md`。`README.md` 的文本内容与原型一致：逐字保留原型的全部文字、章节、表格、引用和图表，不增删、不改写、不修正措辞。唯一的改动是在一级标题下插入一行语言切换链接（D-3）。 |
| D-5 | `README.en.md` 是 `README.md` 的忠实英文翻译，章节、段落、表格和图表一一对应，不增删内容。 |
| D-6 | 原型变化后，`README.md` 和 `README.en.md` 随之更新，保持 D-4、D-5。 |

`/reconcile-impl` 生成 `README.md` 时直接读取 `res/README-proto.md` 作为素材。意图允许两级调谐读取 `res/` 中的外部文件（S-6）；选择读原文而不是在诠释里另存一份，是 Agent 的决定：中文版文本要与原型一致，原文本身最可靠。这里的原型只作为文档素材使用，`/reconcile-impl` 不需要把它当作意图来核对。原型讲述的理念同时已在 [IDD 理念](concept.md) 中完整讲述。

以下是 Agent 的决定：语言切换链接放在一级标题下方，格式为当前语言加粗、另一种语言为链接，例如中文版写 `**简体中文** | [English](./README.en.md)`，英文版写 `[简体中文](./README.md) | **English**`。

## 验收用例

| 编号 | 场景 | 预期 |
| --- | --- | --- |
| A-D1 | 把 `README.md` 去掉语言切换链接所在行及紧随其后的一个空行，再与 `res/README-proto.md` 做 diff | 没有差异。 |
| A-D2 | 打开 `README.md` | 一级标题下有指向 `README.en.md` 的链接。 |
| A-D3 | 打开 `README.en.md` | 英文；一级标题下有指向 `README.md` 的链接；章节、段落、表格和图表与 `README.md` 一一对应。 |
| A-D4 | 点击两个版本中的语言切换链接 | 都能跳到另一个版本。 |
