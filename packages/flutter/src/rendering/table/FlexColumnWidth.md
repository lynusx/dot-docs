---
title: FlexColumnWidth
slug: FlexColumnWidth-class
---

在所有其他列都完成布局后，通过占据剩余空间的一部分来确定该列的尺寸。

举例来说，如果两列都设置了 [FlexColumnWidth]，那么这两列会各占一半空间。

这是为列设置尺寸的一种廉价方式。

## 构造函数

### new

```dart
const FlexColumnWidth([double value = 1.0])
```

基于所有其他列完成布局后剩余空间的一个比例创建一个列宽。

## 实例属性

### value

在所有其他列完成布局后，该列应占用剩余空间的比例。
