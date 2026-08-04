---
title: RenderRotatedBox
slug: RenderRotatedBox-class
---

Rotates its child by a integral number of quarter turns.

Unlike [RenderTransform], which applies a transform just prior to painting, this object applies its rotation prior to layout, which means the entire rotated box consumes only as much space as required by the rotated child.

## 构造函数

### new

```dart
RenderRotatedBox({required int quarterTurns, RenderBox? child})
```

Creates a rotated render box.

## 实例属性

### quarterTurns
no setter
The number of clockwise quarter turns the child should be rotated.

