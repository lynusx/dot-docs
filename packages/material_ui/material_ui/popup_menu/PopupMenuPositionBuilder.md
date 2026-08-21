---
title: PopupMenuPositionBuilder
slug: PopupMenuPositionBuilder-typedef
---

```dart
typedef PopupMenuPositionBuilder =
    RelativeRect Function(BuildContext context, BoxConstraints constraints)
```

一个构建器，创建用于定位弹出菜单的 [RelativeRect]。[BuildContext] 和 [BoxConstraints] 均来自显示此菜单的 [PopupRoute]。

返回的 [RelativeRect] 决定了弹出菜单相对于 [Navigator] 的 overlay 边界的位置。调用此回调时，菜单的尺寸尚未确定，因为它取决于菜单项和菜单的其他属性。

[RelativeRect] 所使用的坐标系原点位于 [Navigator] 的 overlay 左上角。y 坐标为正表示向下（原点下方），x 坐标为正表示原点右侧。

另请参阅：

- [RelativeRect.fromLTRB]，根据左、上、右、下坐标创建 [RelativeRect]。
- [RelativeRect.fromRect]，根据两个 [Rect] 创建 [RelativeRect]，其中一个表示弹出菜单的大小，另一个表示 overlay 的大小。
