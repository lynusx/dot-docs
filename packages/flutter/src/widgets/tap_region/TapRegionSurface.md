---
title: TapRegionSurface
slug: TapRegionSurface-class
---

一个组件，用于在检测到某组已注册区域内部或外部发生点按时发出通知，且不参与[手势消歧](https://flutter.dev/to/gesture-disambiguation)系统。

这些区域是通过在组件树中相关区域周围添加 [TapRegion] 组件来定义的，它们会向该 [TapRegionSurface] 注册。每个点按区域都可以通过指定 [TapRegion.groupId] 选择性地归属于某个分组，同一 groupId 下的所有区域会像同一个区域一样共同作用。

当检测到某已注册区域或区域分组之外发生了按下或抬起时，会分别调用其 [TapRegion.onTapOutside] 或 [TapRegion.onTapUpOutside] 回调。如果点按发生在分组中某个成员之外，但在另一个成员之内，则不会发出通知。

当检测到某已注册区域或区域分组内部发生了按下或抬起时，会分别调用其 [TapRegion.onTapInside] 或 [TapRegion.onTapUpInside] 回调。如果点按发生在分组中某个成员内部，则所有成员都会收到通知。

[TapRegionSurface] 应当定义在能够涵盖所有需要监测点按事件的最高层级。通常是整个应用的最外层。如果没有覆盖整个应用，那么发生在 [TapRegionSurface] 之外的点按将被忽略，不会为这些事件调用任何 [TapRegion.onTapOutside] 或 [TapRegion.onTapUpOutside]。[WidgetsApp]、[MaterialApp] 和 [CupertinoApp] 都会自动在整个应用外层包含一个 [TapRegionSurface]。

[TapRegionSurface] 不参与[手势消歧](https://flutter.dev/to/gesture-disambiguation)系统，因此如果同时存在多个活跃的 [TapRegionSurface]，它们都会各自触发，[GestureDetector] 或其他指针事件处理器识别到的其他手势也是如此。

[TapRegion] 只会向距其最近的祖先 [TapRegionSurface] 注册。

另请参阅：

- [RenderTapRegionSurface]，该组件插入渲染树中的渲染对象。
- <https://flutter.dev/to/gesture-disambiguation>，了解手势系统及其如何对输入进行消歧的更多信息。

## 构造函数

### new

```dart
const TapRegionSurface({Key? key, required Widget? child})
```

创建一个 const 的 [RenderTapRegionSurface]。

[child] 属性是必需的。
