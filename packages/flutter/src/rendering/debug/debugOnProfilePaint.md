---
title: debugOnProfilePaint
slug: debugOnProfilePaint-variable
---

每帧每个被绘制的 [RenderObject] 都会调用此回调。

此回调只在调试构建（debug build）中被调用。

另请参阅：

- [debugProfilePaintsEnabled]，执行类似操作，但添加的是 `dart:developer.Timeline` 事件，而非调用回调。
- [debugOnRebuildDirtyWidget]，对正在构建的组件执行类似操作。
- [WidgetInspectorService]，在启用 `ext.flutter.inspector.trackRepaintWidgets` 服务扩展时，使用 [debugOnProfilePaint] 回调生成聚合性能统计信息，描述发生了哪些绘制及其发生时间。
