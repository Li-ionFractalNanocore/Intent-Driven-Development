# 功能意图

完整功能叙述见 res/README-proto.md。
实现IDD的完整工作流。
实现两级调谐的功能。
一个skill叫/reconcile-intp，一个叫/reconcile-impl。
/reconcile-intp会先检查intents中的矛盾点，确定矛盾点都澄清并排除后再进行下一步。
/reconcile-intp需要对比上一次调谐后intens的变化，再根据变化调整interpretations中的内容。我觉得应该需要记录上次调谐时的commit id。我建议这个固定index.md中记录。
/reconcile-impl的处理对象是interpretations中的内容，不需要考虑intents。
/idd-help解释idd的流程和这套skill的用法。
skills里不涉及具体的目录布局，布局的限制应该由intents提出。
有些文件会跨越两级调谐，比如需要原样使用的原稿、图片，素材直接放到intents不一定合适，所以我们保留两级调谐读使用者指定的外部文件的能力。例如目前项目中的res目录中的文件。
/add-intent，这个技能负责向intents中添加intent，做到保持用户原文但是可以帮用户找合适的位置，并维持索引结构。