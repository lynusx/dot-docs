---
title: DragBoundary
slug: DragBoundary-class
---

为其后代提供一个 [DragBoundaryDelegate]，该 delegate 所对应的边界由本组件定义。

[forRectOf] 和 [forRectMaybeOf] 会为类型为 [Rect] 的拖拽对象返回一个 delegate。

{@tool dartpad}
本示例演示了如何将一个红色方块的拖拽范围限制在一个绿色方块的边界之内。

** See code in examples/api/lib/widgets/gesture_detector/gesture_detector.3.dart **
{@end-tool}

## 构造函数

### new

```dart
const DragBoundary({required Widget child, Key? key})
```

创建一个为其后代提供边界的组件。

## 静态方法

### forRectMaybeOf

```dart
DragBoundaryDelegate<Rect>? forRectMaybeOf(
  BuildContext context, {
  bool useGlobalPosition = true,
})
```

{@macro flutter.widgets.DragBoundary.forRectOf}

如果没有找到祖先节点，则返回 null。

### forRectOf

```dart
DragBoundaryDelegate<Rect> forRectOf(
  BuildContext context, {
  bool useGlobalPosition = true,
})
```

{@template flutter.widgets.DragBoundary.forRectOf}
从最近的祖先 [DragBoundary] 获取其类型为 [Rect] 的 [DragBoundaryDelegate]。

[useGlobalPosition] 指定是否以全局坐标获取类型为 [Rect] 的 [DragBoundaryDelegate]。如果为 false，则使用该边界的本地坐标。默认值为 true。
{@endtemplate}

如果没有找到 [DragBoundary] 祖先，该方法会返回一个允许拖拽对象自由移动的 delegate。
