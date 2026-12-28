# 仓库布局与调谐产物范围

## 布局

| 路径 | 内容 | 依据 |
| --- | --- | --- |
| `intents/` | 创作者的意图，`index.md` 是意图索引。 | 现有布局 |
| `res/` | 外部文件：创作者指定、两级调谐都可以读取的原样素材（S-6）。 | 意图 |
| `res/README-proto.md` | README 原型，也是完整的功能叙述。 | 意图 |
| `interpretations/` | 诠释，按传统开发的 docs 布局组织，完整自包含。 | 意图 |
| `interpretations/index.md` | 诠释索引和调谐基线。 | 意图要求基线记在 `index.md`；放在诠释一侧是 Agent 的决定，见 [skill 设计](skills.md#调谐基线) |
| `interpretations/requirements/` | 需求：理念、功能要求、验收用例。 | 现有布局 |
| `interpretations/design/` | 设计：布局、skill 结构等决定。 | 现有布局 |
| `skills/<skill 名>/SKILL.md` | 三个 skill 的源文件，位于项目根目录的 `skills/`。 | 意图要求放到项目的 `skills/` 目录；一个 skill 一个目录是 Agent 的决定 |
| `README.md`、`README.en.md` | 仓库根目录的中英文 README。 | 意图要求生成；放在根目录是 Agent 的决定 |

## 调谐产物范围

`/reconcile-impl` 的产物：

- `skills/` 下的三个 skill；
- 根目录的 `README.md` 和 `README.en.md`。

`/reconcile-impl` 不改动的文件：

- `intents/` 下的全部文件；
- `res/` 下的全部文件。意图允许两级调谐读取这些外部文件；只读不改是 Agent 的决定（S-6）。`/reconcile-impl` 读取 `res/README-proto.md` 作为 README 素材，见 [文档需求](../requirements/docs.md)；
- `interpretations/` 下的文件，`index.md` 中的 `impl:` 基线行除外；
- `.agents/` 目录。它被 `.gitignore` 忽略，是创作者本地安装 skill 的位置，由创作者自行管理（例如链接到 `skills/`）。这条范围划分是 Agent 的决定。

## Agent 决定

以下选择不是创作者的要求，可以随时推翻：

- 诠释用中文写，与意图的语言一致。意图只要求 skill 用英文。
- README 放在仓库根目录，与 `intents/` 平级。
