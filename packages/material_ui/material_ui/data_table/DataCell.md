---
title: DataCell
slug: DataCell-class
---

[DataTable] 中某个单元格的数据。

[DataTable] 中的每个 [DataRow] 都必须提供一份 [DataCell] 对象列表,该列表在新建 [DataRow] 构造函数的 `cells` 参数中传入。

## 构造函数

### new

```dart
const DataCell(
  Widget child, {
  bool placeholder = false,
  bool showEditIcon = false,
  GestureTapCallback? onTap,
  GestureLongPressCallback? onLongPress,
  GestureTapDownCallback? onTapDown,
  GestureTapCallback? onDoubleTap,
  GestureTapCancelCallback? onTapCancel,
})
```

创建一个对象,用于保存 [DataTable] 中某个单元格的数据。

第一个参数是该单元格要显示的组件,通常是 [Text] 或 [DropdownButton] 组件。

如果该单元格没有数据,则应改为提供一个带占位文本的 [Text] 组件,并将 [placeholder] 参数设为 true。

## 静态属性

### empty

一个没有内容、宽高均为零的单元格。

## 实例属性

### child

该行的数据。

通常是一个 [Text] 组件或 [DropdownButton] 组件。

如果该单元格没有数据,则应改为提供一个带占位文本的 [Text] 组件,并将 [placeholder] 设为 true。

{@macro flutter.widgets.ProxyWidget.child}

### onDoubleTap

在单元格被双击时调用。

如果非 null,点击该单元格将调用此回调。如果为 null(包括 [onTap]、[onLongPress]、[onTapCancel] 和 [onTapDown] 均为 null 的情况),点击该单元格将尝试选中该行(前提是提供了 [DataRow.onSelectChanged])。

### onLongPress

在单元格被长按时调用。

如果非 null,点击该单元格将触发此回调。如果为 null(包括 [onDoubleTap]、[onTap]、[onTapCancel] 和 [onTapDown] 均为 null 的情况),点击该单元格将尝试选中该行(前提是提供了 [DataRow.onSelectChanged])。

### onTap

在单元格被点击时调用。

如果非 null,点击该单元格将调用此回调。如果为 null(包括 [onDoubleTap]、[onLongPress]、[onTapCancel] 和 [onTapDown] 均为 null 的情况),点击该单元格将尝试选中该行(前提是提供了 [DataRow.onSelectChanged])。

### onTapCancel

在用户取消对该单元格已开始的点击手势时调用。

如果非 null,取消点击手势将触发此回调。如果为 null(包括 [onTap]、[onDoubleTap] 和 [onLongPress] 均为 null 的情况),点击该单元格将尝试选中该行(前提是提供了 [DataRow.onSelectChanged])。

### onTapDown

在单元格被按下时调用。

如果非 null,点击该单元格将调用此回调。如果为 null(包括 [onTap]、[onDoubleTap]、[onLongPress] 和 [onTapCancel] 均为 null 的情况),点击该单元格将尝试选中该行(前提是提供了 [DataRow.onSelectChanged])。

### placeholder

[child] 是否实际上是一个占位符。

如果为 true,该单元格的默认文本样式会切换为适用于占位文本的样式。

### showEditIcon

是否在单元格末尾显示一个编辑图标。

这并不会使单元格真正变为可编辑;如果需要编辑行为,调用方必须自行实现(通常从 [onTap] 回调中发起)。

如果设置了此项,通常也应设置 [onTap],否则点击该图标将不会产生任何效果。
