---
title: TableRowInkWell
slug: TableRowInkWell-class
---

Material 上的一块矩形区域，会响应触摸操作，但会将其墨水飞溅效果裁剪到最近表格的当前表格行范围内。

必须存在一个祖先 [Material] 组件才能产生墨水反应效果，还必须存在一个祖先 [Table] 组件来确定行。

[TableRowInkWell] 必须与 [Table] 处于同一坐标空间中（平移变换除外）。如果它被旋转、缩放或做了其他变换，就无法在自身坐标系中以 [Rect] 的形式描述该行的矩形区域，从而不会产生飞溅效果。（通常很容易做到这一点：只需将 [TableRowInkWell] 作为 [Table] 的直接子组件，并把单元格的其他内容放在它内部即可。）

另请参阅：

- [DataTable]，在定义了 [DataRow.onSelectChanged] 且未定义 [DataCell.onTap] 时会使用 [TableRowInkWell]。

## 构造函数

### new

```dart
const TableRowInkWell({
  super.key,
  Widget? child,
  GestureTapCallback? onTap,
  GestureTapCallback? onDoubleTap,
  GestureLongPressCallback? onLongPress,
  ValueChanged<bool>? onHighlightChanged,
  ValueChanged<bool>? onHover,
  GestureTapCallback? onSecondaryTap,
  GestureTapDownCallback? onSecondaryTapDown,
  WidgetStateProperty<Color?>? overlayColor,
  MouseCursor? mouseCursor,
})
```

为表格行创建一个水波纹响应区。
