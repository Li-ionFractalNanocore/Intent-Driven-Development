# Skill 设计

除注明来自意图的部分外，本文的选择都是 Agent 的决定，可以随时推翻。它们沿用当前实现中已有的做法。

## 文件格式

- 每个 skill 一个 `SKILL.md`，带 YAML frontmatter：`name`（不带斜杠的 skill 名）、`description`（一句话用途）、`disable-model-invocation: true`（只在创作者显式调用时运行，Agent 不会自行触发调谐，也不会把对话中的话自行写进意图）。
- 兼容 Codex（S-7，意图）。Codex 要求 `SKILL.md` 带 `name`（不超过 64 个字符）和 `description`，忽略其他 frontmatter 字段，所以上面的 frontmatter 原样保留。Codex 不认 `disable-model-invocation`，它的对应设置在可选文件 `agents/openai.yaml` 中，因此每个 skill 目录再带一个 `agents/openai.yaml`，内容只有：
  ```yaml
  policy:
    allow_implicit_invocation: false
  ```
  这样 Codex 和其他 Agent 都只在显式调用时运行这些 skill。依据：Codex 文档（developers.openai.com/codex/skills）和 `openai/codex` 源码 `codex-rs/skills/src/parser.rs`、`metadata.rs`。
- 正文是给执行 Agent 的指令：先定义术语，再写规则，再写编号步骤。每个关键步骤带一句 “Done when:” 完成标准。
- 正文用英文写（S-2）。除 S-4 的默认值外，不引用任何路径（S-3、S-4）。

## 术语

五个 skill 使用同一套英文术语：

| 术语 | 含义 |
| --- | --- |
| creator | 创作者 |
| intents | 意图 |
| interpretations | 诠释 |
| implementation | 实现 |
| baseline | 调谐基线 |
| reconciliation | 调谐 |
| defaults | S-4 的默认位置 |

## 默认位置

五个 skill 各自写明自己用到的默认值（S-4），措辞一致：

- intents: `intents/` at the project root；
- interpretations: `interpretations/` at the project root；
- `intp:` baseline: `index.md` in the interpretations directory；
- `impl:` baseline: `index.md` at the project root。

每个 skill 都说明：默认值静默使用，不询问创作者；项目的意图或创作者的要求可以覆盖。

## 调谐基线

位置来自意图：`/reconcile-intp` 的基线默认记在诠释目录的 `index.md`，`/reconcile-impl` 的基线默认记在项目根目录的 `index.md`，用户指定时可以覆盖。以下是 Agent 的决定：

- 两个文件中都用标题 `## Reconcile baseline`，下面一行 `- <key>: <commit>`。`/reconcile-intp` 只读写 `intp:` 行，`/reconcile-impl` 只读写 `impl:` 行。
- 基线文件不存在时创建；已存在时只改基线一节，不动文件的其他内容（项目根目录的 `index.md` 可能另有用途）。
- `intp:` 记录第一级执行完矛盾检查（含写入裁决的 commit）后的 HEAD。`impl:` 记录第二级本轮依据的 HEAD。
- `/reconcile-impl` 计算诠释 diff 时忽略 `intp:` 基线行本身的变化。
- 两级的 diff 都包含各自指定的外部文件（S-6）：`/reconcile-intp` 包含意图引用的外部文件，`/reconcile-impl` 包含诠释指定的外部文件。
- 没有记录时视为首次调谐。
- 开始调谐前，若意图（第一级）或诠释（第二级）有未提交的改动，请创作者提交，或经同意后代为提交。

## /reconcile-intp 步骤

1. 确定基线，列出本轮意图变化，包括意图引用的外部文件的变化（P-3、S-6）。
2. 检查矛盾，交创作者裁决；裁决经确认后写入意图并提交，再重新检查（P-1、P-2、P-5）。
3. 逐条把意图变化映射到诠释改动或“无需改动”，参考实际产品，检查诠释漂移（P-7、P-9、P-10、P-11）。
4. 记录 `intp:` 基线；基线文件或基线一节不存在时创建；提议提交诠释（P-4）。
5. 报告（P-12）。

布局：按 S-4 的默认值和补充决定找意图、放诠释；其余布局（包括外部文件的位置、对默认值的覆盖）遵循意图，并写进诠释；意图未提及时保留现有布局；什么都没有时自选，并在诠释中记为 Agent 决定。

## /reconcile-impl 步骤

1. 确定基线，列出本轮诠释变化和诠释指定的外部文件的变化（M-2）。诠释默认在 `interpretations/`，找不到时询问创作者；基线位置、其余位置、外部文件和产物范围从诠释读取，诠释未覆盖时用默认值；范围外的文件和外部文件都不动（S-4、S-6）。
2. 审查实现，每个验收用例得出“符合”“漂移”或“无法验证”（M-2、M-7）。
3. 只修正漂移；有问题的诠释暂缓并标出，建议运行 `/reconcile-intp`（M-3、M-5）。
4. 验证受影响的验收用例并检查已有行为（M-4）。
5. 记录 `impl:` 基线（M-6）。
6. 报告（M-8）。

## /add-intent 步骤

1. 找到意图（S-4）；没有时静默创建 `intents/`（N-5）。读意图索引和各文件，了解现有分类。
2. 判断每段输入能否直接记录：已经是主张的直接进入第 4 步（N-1、N-9）。
3. 辅助成句：对问题、没有立场的感受和指代不清的片段，建议怎么说并请创作者重新表达，或给出几个主张句选项；等创作者重新说出或选中，拒绝时放下（N-6、N-9）。
4. 为每条要记录的句子选文件和位置，必要时新建文件（N-3、N-7）。
5. 逐字写入创作者的话或选中的选项；新建文件或还没有索引时更新或建立索引（N-2、N-4）。
   Done when: 意图的 diff 中只有创作者说出或选中的句子和索引项。
6. 报告写入位置和未写入的内容，提议提交，提示运行 `/reconcile-intp`（N-8）。

## /imagine 步骤

1. 找到意图（S-4）；没有时静默创建 `intents/`（I-7）。读意图索引和各文件，了解已经钉住了什么（I-3）。
2. 说明流程的大致阶段，然后按阶段引导：起点画面、行为、形态。每次一个开放问题，顺着创作者的方向追下去，创作者可以跳过问题或阶段、随时结束（I-2、I-9）。需要时把听到的内容复述成候选陈述，供创作者采用或用自己的话改述（I-4）。
3. 整理候选：逐字摘出创作者的主张句和明确采用的候选陈述；问题和未成形的设想按 `/add-intent` 的方式辅助成句，创作者不接受时放在一边（I-4、I-5）。
4. 列出候选，由创作者选择要记录哪些（I-6）。
5. 按 `/add-intent` 的规则选位置、逐字写入、维护索引（I-7）。
   Done when: 意图的 diff 中只有创作者选定的句子和索引项。
6. 报告写入位置和未写入的内容，提议提交，提示运行 `/reconcile-intp`（I-8）。

## /idd-help 内容

正文内嵌一份 IDD 简介：I³ 三层及各自规则、意图是主张而非疑问、一轮开发的四步（写意图或用 `/add-intent`、`/imagine`、`/reconcile-intp`、`/reconcile-impl`、体验）、五个 skill 的使用时机（`/add-intent` 帮创作者把话说成能记录的主张再记录，`/imagine` 按流程引导想象产品的行为和形态并记录多条）、基线的作用和默认位置、默认目录、零改动即成功、其余布局规则写进意图并可以覆盖默认值、调用写法因 Agent 而异（例如 Codex 用 `$`）（H-1 至 H-5）。介绍当前项目状态时，查看项目的意图位置和两处基线（或诠释覆盖后的位置）。
