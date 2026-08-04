---
title: SelectionRect
slug: SelectionRect-class
---

Represents a selection rect for a character and it's position in the text.

This is used to report the current text selection rect and position data to the engine for Scribble support on iPadOS 14.

## 构造函数

### new

```dart
const SelectionRect({
  required int position,
  required Rect bounds,
  TextDirection direction = TextDirection.ltr,
})
```

Constructor for creating a [SelectionRect] from a text [position] and [bounds].

## 实例属性

### bounds
The rectangle representing the bounds of this selection rect within the currently focused [RenderEditable]'s coordinate space.

### direction
The direction text flows within this selection rect.

### position
The position of this selection rect within the text String.

