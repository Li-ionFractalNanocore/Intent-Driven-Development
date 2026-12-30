# 功能意图

## 总体

完整功能叙述见 res/README-proto.md。
实现IDD的完整工作流。
实现两级调谐的功能。

## 调谐技能

一个skill叫/reconcile-intp，一个叫/reconcile-impl。
/reconcile-intp会先检查intents中的矛盾点，确定矛盾点都澄清并排除后再进行下一步。
/reconcile-intp需要对比上一次调谐后intens的变化，再根据变化调整interpretations中的内容。我觉得应该需要记录上次调谐时的commit id。
/reconcile-impl的处理对象是interpretations中的内容，不需要考虑intents。
/reconcile-intp的基线固定在interpretations的目录中的index.md文件记录。/reconcile-impl的固定在项目目录的index.md文件记录。这两个作为默认位置，用户指定可以覆盖。
没有特殊要求时，调谐结束前的最后一步应该是commit本次调谐生成的变更，落实基线。

## 辅助技能

/add-intent，这个技能负责向intents中添加intent，辅助用户说出能记录到intents的句子（例如：告诉用户怎么说合适，让用户重新表达；或者提供几个选项），并记录，同时维持索引结构。
/imagine，实际上是/add-intent的复数形式，但是会通过流程引导用户想象产品的行为、形态，形成能作为intents表达的内容。
/add-intent和/imagine，都会涉及和已有intent的冲突问题，agent应当先理解已有意图，找到可能冲突、推翻、重复的意图，询问用户是否要更改、删除、重写之前的意图。给用户建议的修改方式或者选项。如果仅仅是收紧之前的意图，那么给用户提示，流程可以继续进行。如果用户拒绝修改，那么继续添加。
/idd-help解释idd的流程和这套skill的用法。

## 目录与外部文件

skills里不涉及具体的目录内部布局，布局的要求应该由intents提出。除了我们默认的文件夹和文件。默认值让用户在没有指定具体目录时有一个静默的选择，不必频繁被打扰。默认值可以被用户的要求覆盖。
有些文件会跨越两级调谐，比如需要原样使用的原稿、图片，素材直接放到intents不一定合适，所以我们保留两级调谐读使用者指定的外部文件的能力。例如目前项目中的res目录中的文件。
