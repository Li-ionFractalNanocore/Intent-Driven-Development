# 诠释索引

这里是 Agent 根据意图写成的诠释：需求、验收用例和设计决定。它们可以大幅改写，铁律只有意图。`/reconcile-impl` 只依据这里的内容工作。

## 文件

| 文件 | 内容 |
| --- | --- |
| [requirements/concept.md](requirements/concept.md) | IDD 理念的完整讲述 |
| [requirements/skills.md](requirements/skills.md) | 三个 skill 的要求和验收用例 |
| [requirements/docs.md](requirements/docs.md) | README 的要求和验收用例 |
| [design/layout.md](design/layout.md) | 仓库布局、调谐产物范围 |
| [design/skills.md](design/skills.md) | skill 的文件格式、调谐基线、步骤结构 |

## 意图对照

| 意图文件 | 对应诠释 |
| --- | --- |
| `res/README-proto.md`（`feature.md`、`docs.md` 引用） | requirements/concept.md；requirements/skills.md（S-5、P-*、M-*、H-*）；requirements/docs.md（D-4） |
| `intents/feature.md` | requirements/skills.md（含 S-6）；design/skills.md；design/layout.md（`res/`） |
| `intents/tech.md` | requirements/skills.md（S-1） |
| `intents/constraint.md` | requirements/skills.md（S-2、S-3）；design/layout.md |
| `intents/docs.md` | requirements/docs.md；design/layout.md |

## Reconcile baseline

- intp: c5de4c1d6790cf33431019737a27f9b493860404
- impl: 3b810223596bb13b6af83e0471ec603886a067b6
