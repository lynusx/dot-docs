---
title: MagnifierInfo
slug: MagnifierInfo-class
---

一个数据类，包含文本布局及选择手势的几何信息，用于定位放大镜。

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

根据提供的几何值构造一个 [MagnifierInfo]。

## 静态属性

### empty

所有值都为 0 的常量 [MagnifierInfo]。

## 实例属性

### caretRect

放大镜应跟随的手柄的矩形区域。

### currentLineBoundaries

放大镜应显示的当前行的矩形区域，未考虑输入框的任何内边距，仅依据首尾字符的位置确定。

### fieldBounds

放大镜所绑定的整个文本框的边界。

### globalGesturePosition

放大镜应显示位置处的手势偏移量。
