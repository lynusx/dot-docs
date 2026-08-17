---
title: SelectionGeometry
slug: SelectionGeometry-class
---

当前选区的几何信息。

包括选区起始和结束位置、行高、包含选区的矩形等细节。此信息用于在移动端平台上绘制选择控件。

几何信息中的位置使用 [SelectionHandler] 或 [Selectable] 的本地坐标。

## 构造函数

### new

```dart
const SelectionGeometry({
  SelectionPoint? startSelectionPoint,
  SelectionPoint? endSelectionPoint,
  List<Rect> selectionRects = const <Rect>[],
  required SelectionStatus status,
  required bool hasContent,
})
```

创建一个选区几何信息对象。

如果 [startSelectionPoint] 和 [endSelectionPoint] 中任意一个不为 null，则 [status] 不能为 [SelectionStatus.none]。

## 实例属性

### endSelectionPoint

选区结束处的几何信息。

此信息用于绘制移动端选择控件。选区结束处的 [SelectionPoint.localPosition] 通常位于选区高亮末尾，即结束选择控点应绘制的位置。

在大多数情况下，正向选择时 [SelectionPoint.handleType] 应为 [TextSelectionHandleType.right]，反向选择时应为 [TextSelectionHandleType.left]。

如果选区结束处不在显示区域内（例如选区位于视口之外，或被可滚动组件保持存活），则该值可以为 null。

### hasContent

[Selectable] 或 [SelectionHandler] 中是否存在任何可选内容。

### hasSelection

无设置器
是否存在正在进行的选区。

### selectionRects

包含此选区的一组矩形（如果存在选区），使用所在 [Selectable] 的本地坐标。

### startSelectionPoint

选区起始处的几何信息。

此信息用于绘制移动端选择控件。选区起始处的 [SelectionPoint.localPosition] 通常位于选区高亮开头，即起始选择控点应绘制的位置。

在大多数情况下，正向选择时 [SelectionPoint.handleType] 应为 [TextSelectionHandleType.left]，反向选择时应为 [TextSelectionHandleType.right]。

如果选区起始处不在显示区域内（例如选区位于视口之外，或被可滚动组件保持存活），则该值可以为 null。

### status

[Selectable] 或 [SelectionHandler] 中正在进行的选区状态。

## 实例方法

### copyWith

```dart
SelectionGeometry copyWith({
  SelectionPoint? startSelectionPoint,
  SelectionPoint? endSelectionPoint,
  List<Rect>? selectionRects,
  SelectionStatus? status,
  bool? hasContent,
})
```

复制此对象，并更新为给定的值。
