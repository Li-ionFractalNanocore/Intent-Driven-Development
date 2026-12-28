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