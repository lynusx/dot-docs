---
title: SelectionPoint
slug: SelectionPoint-class
---

一个选择点的几何信息。

## 构造函数

### new

```dart
const SelectionPoint({
  required Offset localPosition,
  required double lineHeight,
  required TextSelectionHandleType handleType,
})
```

创建一个选择点对象。

## 实例属性

### handleType

在此选择点处应使用的选择控点类型。

用于构建移动端选择控点。

### lineHeight

此选择点处的行高。

### localPosition

此选择点在所在 [Selectable] 的本地坐标中的位置。
