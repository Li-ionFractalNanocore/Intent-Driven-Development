# 功能意图

实现IDD的完整工作流。
实现两级调谐的功能，功能参考 README.md。
一个skill叫/reconcile-intp，一个叫/reconcile-impl。
/reconcile-intp会先检查intents中的矛盾点，确定矛盾点都澄清并排除后再进行下一步。
/reconcile-intp需要对比上一次调谐后intens的变化，再根据变化调整interpretations中的内容。我觉得应该需要记录上次调谐时的commit id。
/idd-help解释idd的流程和这套skill的用法。