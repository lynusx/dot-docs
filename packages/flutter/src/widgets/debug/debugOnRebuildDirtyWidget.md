---
title: debugOnRebuildDirtyWidget
slug: debugOnRebuildDirtyWidget-variable
---

每帧为每个被构建的脏组件调用的回调。

此回调仅在调试构建中被调用。

另请参阅：

- [debugPrintRebuildDirtyWidgets]，做类似的事，但把信息记录到控制台而非调用回调。
- [debugOnProfilePaint]，为 [RenderObject] 绘制做类似的事。
- [WidgetInspectorService]，当 `ext.flutter.inspector.trackRebuildDirtyWidgets` 服务扩展启用时，它使用 [debugOnRebuildDirtyWidget] 回调来生成汇总的性能统计信息，描述发生了哪些组件重建。
