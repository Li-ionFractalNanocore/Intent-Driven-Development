# 诠释索引

这里是 Agent 根据意图写成的诠释：需求、验收用例和设计决定。它们可以大幅改写，铁律只有意图。`/reconcile-impl` 只依据这里的内容工作。

## 文件

| 文件 | 内容 |
| --- | --- |
| [requirements/concept.md](requirements/concept.md) | IDD 理念的完整讲述 |
| [requirements/skills.md](requirements/skills.md) | 四个 skill 的要求、默认位置和验收用例 |
| [requirements/docs.md](requirements/docs.md) | README 的要求和验收用例 |
| [design/layout.md](design/layout.md) | 仓库布局、调谐产物范围、基线迁移 |
| [design/skills.md](design/skills.md) | skill 的文件格式、默认位置、调谐基线、步骤结构 |

## 意图对照

| 意图文件 | 对应诠释 |
| --- | --- |
| `res/README-proto.md`（`feature.md`、`docs.md` 引用） | requirements/concept.md；requirements/skills.md（S-5、P-*、M-*、H-*、N-6）；requirements/docs.md（D-4） |
| `intents/feature.md` | requirements/skills.md（S-1、S-4、S-6、P-4、M-6、N-*）；design/skills.md；design/layout.md（`res/`、两处基线） |
| `intents/tech.md` | requirements/skills.md（S-1） |
| `intents/constraint.md` | requirements/skills.md（S-2、S-3、S-4）；design/layout.md |
| `intents/docs.md` | requirements/docs.md；design/layout.md |

## Reconcile baseline

- intp: 05cf162257f21f5744be5b7b3d14b28f77c920ae
- impl: 3b810223596bb13b6af83e0471ec603886a067b6
