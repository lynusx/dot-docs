---
title: RenderTapRegionSurface
slug: RenderTapRegionSurface-class
---

一个渲染对象，用于在一组已注册区域的内部或外部发生点按时发出通知，且不参与[手势消歧](https://flutter.dev/to/gesture-disambiguation)系统（除非 [TapRegion.consumeOutsideTaps] 为 true 时会消费按下事件）。

这些区域是通过在渲染树中围绕目标区域添加 [RenderTapRegion] 渲染对象来定义的，它们会向这个 [RenderTapRegionSurface] 注册。每个点按区域都可以通过指定 [RenderTapRegion.groupId] 选择性地归入某个分组，具有相同 groupId 的所有区域会表现得像同一个区域。

当检测到已注册区域或区域分组之外发生按下或抬起时，会分别调用其 [TapRegion.onTapOutside] 或 [TapRegion.onTapUpOutside] 回调。如果点按位于分组中某个成员之外，但位于另一个成员之内，则不会发出通知。

当检测到已注册区域或区域分组之内发生按下或抬起时，会分别调用其 [TapRegion.onTapInside] 或 [TapRegion.onTapUpInside] 回调。如果点按位于分组中某个成员之内，则该分组所有成员都会收到通知。

[RenderTapRegionSurface] 应当定义在能够覆盖所有需要监测点按的整个区域的最高层级，通常是围绕整个应用。如果没有覆盖整个应用，那么 [RenderTapRegionSurface] 之外的点按会被忽略，不会为这些事件发出任何 [RenderTapRegion.onTapOutside] 或 [RenderTapRegion.onTapUpOutside] 调用。[WidgetsApp]、[MaterialApp] 和 [CupertinoApp] 会自动在整个应用外围包含一个 [RenderTapRegionSurface]。

[RenderTapRegionSurface] 不参与[手势消歧](https://flutter.dev/to/gesture-disambiguation)系统，因此如果同时存在多个活跃的 [RenderTapRegionSurface]，它们都会触发，[GestureDetector] 或其他指针事件处理程序识别到的任何其他手势也同样会触发。

[RenderTapRegion] 只会向最近的祖先 [RenderTapRegionSurface] 注册。

另请参阅：

- [TapRegionSurface]，一个把 [RenderTapRegionSurface] 插入渲染树的组件。
- [TapRegionRegistry.of]，可用于查找最近的祖先 [RenderTapRegionSurface]（它是一个 [TapRegionRegistry]）。
