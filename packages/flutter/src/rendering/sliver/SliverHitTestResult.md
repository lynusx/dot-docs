---
title: SliverHitTestResult
slug: SliverHitTestResult-class
---

对 [RenderSliver] 执行命中测试的结果。

此类的实例会被传给 [RenderSliver.hitTest]，用来记录命中测试的结果。

## 构造函数

### new

```dart
SliverHitTestResult()
```

创建一个用于对 [RenderSliver] 进行命中测试的空命中测试结果。

### wrap

```dart
SliverHitTestResult.wrap(HitTestResult result)
```

包装 `result`，创建一个实现了 [SliverHitTestResult] 协议、用于对 [RenderSliver] 进行命中测试的 [HitTestResult]。

此方法由在 [RenderSliver] 世界和非 [RenderSliver] 世界之间进行适配的 [RenderObject] 使用，用于将（[HitTestResult] 的某个子类型）转换为 [SliverHitTestResult]，以便对 [RenderSliver] 进行命中测试。

添加到返回的 [SliverHitTestResult] 中的 [HitTestEntry] 实例，也会被添加到被包装的 `result` 中（两者共享同一份用于存储 [HitTestEntry] 实例的底层数据结构）。

另请参阅：

- [HitTestResult.wrap]，将 [SliverHitTestResult] 转换回通用的 [HitTestResult]。
- [BoxHitTestResult.wrap]，将 [SliverHitTestResult] 转换为 [BoxHitTestResult]，以便对 [RenderBox] 子级进行命中测试。

## 实例方法

### addWithAxisOffset

```dart
bool addWithAxisOffset({
  required Offset? paintOffset,
  required double mainAxisOffset,
  required double crossAxisOffset,
  required double mainAxisPosition,
  required double crossAxisPosition,
  required SliverHitTest hitTest,
})
```

将 `mainAxisPosition` 和 `crossAxisPosition` 转换为某个子级的本地坐标系，以便对该子级进行命中测试。

对子级的实际命中测试需要在提供的 `hitTest` 回调中实现，调用该回调时会传入转换后的 `position` 作为参数。

在转换过程中，`mainAxisOffset` 会从 `mainAxisPosition` 中减去，`crossAxisOffset` 会从 `crossAxisPosition` 中减去。

`paintOffset` 描述的是：在给定的 `mainAxisPosition` 和 `crossAxisPosition` 处绘制的一个点，在应用 `mainAxisOffset` 和 `crossAxisOffset` 之后，其绘制位置将如何变化。此 `paintOffset` 用于将 [PointerEvent] 正确转换到事件接收者的本地坐标系。

如果 `mainAxisOffset` 和 `crossAxisOffset` 都为零，`paintOffset` 可以为空。

该函数返回 `hitTest` 的返回值。
