# 诠释索引

这里是 Agent 根据意图写成的诠释：需求、验收用例和设计决定。它们可以大幅改写，铁律只有意图。`/reconcile-impl` 只依据这里的内容工作。

## 文件

| 文件 | 内容 |
| --- | --- |
| [requirements/concept.md](requirements/concept.md) | IDD 理念的完整讲述 |
| [requirements/skills.md](requirements/skills.md) | 五个 skill 的要求、默认位置和验收用例 |
| [requirements/docs.md](requirements/docs.md) | README 的要求、排版、安装与使用一节、LICENSE 说明和验收用例 |
| [design/layout.md](design/layout.md) | 仓库布局、调谐产物范围、IDD 管理范围外的文件 |
| [design/skills.md](design/skills.md) | skill 的文件格式（含 Codex 兼容）、默认位置、调谐基线、步骤结构 |

## 意图对照

| 意图文件 | 对应诠释 |
| --- | --- |
| `res/README-proto.md`（`feature.md`、`docs.md` 引用） | requirements/concept.md；requirements/skills.md（S-5、P-*、M-*、H-*、N-2、N-6、I-4、I-9）；requirements/docs.md（D-4、D-7） |
| `intents/feature.md` | requirements/skills.md（S-1、S-4、S-6、S-8、P-4、P-13、M-6、M-9、N-1、N-9、N-10、I-1、I-2、I-10）；design/skills.md；design/layout.md（`res/`、两处基线） |
| `intents/tech.md` | requirements/skills.md（S-1、S-7、H-5、A-19、A-20）；design/skills.md（文件格式）；design/layout.md（`agents/openai.yaml`） |
| `intents/constraint.md` | requirements/skills.md（S-2、S-3、S-4）；design/layout.md（含 `LICENSE`） |
| `intents/docs.md` | requirements/docs.md（D-1 至 D-8）；design/layout.md（`LICENSE`） |

## Reconcile baseline

- intp: f70e1f03a75c9720181ba2f0374c5032d17daec1
