---
title: TextSelectionToolbarAnchors
slug: TextSelectionToolbarAnchors-class
---

文本选择工具栏的位置信息。

通常，菜单会尝试将自身定位在 [primaryAnchor]，如果无法做到，则会改用 [secondaryAnchor]（如果存在的话）。

另请参阅：

- [AdaptiveTextSelectionToolbar.anchors]，其类型就是本类型。

## 构造函数

### new

```dart
const TextSelectionToolbarAnchors({
  required Offset primaryAnchor,
  Offset? secondaryAnchor,
})
```

直接根据锚点创建一个 [TextSelectionToolbarAnchors] 实例。

### fromSelection

```dart
TextSelectionToolbarAnchors.fromSelection({
  required RenderBox renderBox,
  required double startGlyphHeight,
  required double endGlyphHeight,
  required List<TextSelectionPoint> selectionEndpoints,
})
```

为某个选区创建一个 [TextSelectionToolbarAnchors] 实例。

## 静态方法

### getSelectionRect

```dart
Rect getSelectionRect(
  RenderBox renderBox,
  double startGlyphHeight,
  double endGlyphHeight,
  List<TextSelectionPoint> selectionEndpoints,
)
```

以全局坐标返回覆盖给定 [RenderBox] 中给定选区的 [Rect]。

## 实例属性

### primaryAnchor

工具栏应当尝试将自身定位到的位置。

如果工具栏在该位置放不下，则在 [secondaryAnchor] 存在时使用它。

### secondaryAnchor

如果 [primaryAnchor] 不可行，应使用的备用位置。
