---
title: TextSelectionPoint
slug: TextSelectionPoint-class
---

Represents the coordinates of the point in a selection, and the text direction at that point, relative to top left of the [RenderEditable] that holds the selection.

## 构造函数

### new

```dart
const TextSelectionPoint(Offset point, TextDirection? direction)
```

Creates a description of a point in a text selection.

## 实例属性

### direction
Direction of the text at this edge of the selection.

### point
Coordinates of the lower left or lower right corner of the selection, relative to the top left of the [RenderEditable] object.

