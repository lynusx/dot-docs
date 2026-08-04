---
title: MagnifierInfo
slug: MagnifierInfo-class
---

A data class that contains the geometry information of text layouts and selection gestures, used to position magnifiers.

## 构造函数

### new

```dart
const MagnifierInfo({
  required Offset globalGesturePosition,
  required Rect caretRect,
  required Rect fieldBounds,
  required Rect currentLineBoundaries,
})
```

Constructs a [MagnifierInfo] from provided geometry values.

## 静态属性

### empty
Const [MagnifierInfo] with all values set to 0.

## 实例属性

### caretRect
The rect of the handle that the magnifier should follow.

### currentLineBoundaries
The rect of the current line the magnifier should be shown at, without taking into account any padding of the field; only the position of the first and last character.

### fieldBounds
The bounds of the entire text field that the magnifier is bound to.

### globalGesturePosition
The offset of the gesture position that the magnifier should be shown at.

