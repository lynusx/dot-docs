---
title: ChildLayoutHelper
slug: ChildLayoutHelper-class
---

一组静态函数的集合，用于使用给定的一组 [BoxConstraints] 布局 [RenderBox] 子组件。

所有这些函数都符合 [ChildLayouter] 签名。

## 静态方法

### dryLayoutChild

```dart
Size dryLayoutChild(RenderBox child, BoxConstraints constraints)
```

返回该 [RenderBox] 如果以给定 [BoxConstraints] 布局时会具有的 [Size]。

此方法会对给定的 [RenderBox] 调用 [RenderBox.getDryLayout]。

此方法只应由所提供的 [RenderBox] 子组件的父组件调用，因为它会将父子组件绑定在一起（如果子组件被标记为脏，父组件也会被标记为脏）。

另请参阅：

- [layoutChild]，它会以给定约束实际布局该子组件。

### getBaseline

```dart
double? getBaseline(
  RenderBox child,
  BoxConstraints constraints,
  TextBaseline baseline,
)
```

调用 [RenderBox.getDistanceToBaseline] 的便捷函数。

给定的 `child` 必须已经以 `constraints` 完成布局。

### getDryBaseline

```dart
double? getDryBaseline(
  RenderBox child,
  BoxConstraints constraints,
  TextBaseline baseline,
)
```

调用 [RenderBox.getDryBaseline] 的便捷函数。

### layoutChild

```dart
Size layoutChild(RenderBox child, BoxConstraints constraints)
```

以给定约束布局该 [RenderBox]，并返回其 [Size]。

此方法会对给定的 [RenderBox] 调用 [RenderBox.layout]，并将 `parentUsesSize` 设为 true 以获取其 [Size]。

此方法只应由所提供的 [RenderBox] 子组件的父组件调用，因为它会将父子组件绑定在一起（如果子组件被标记为脏，父组件也会被标记为脏）。

另请参阅：

- [dryLayoutChild]，它不会对子组件执行真正的布局。
