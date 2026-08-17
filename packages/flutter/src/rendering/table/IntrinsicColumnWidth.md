---
title: IntrinsicColumnWidth
slug: IntrinsicColumnWidth-class
---

根据该列中所有单元格的固有尺寸来确定列的尺寸。

这是为列设置尺寸开销非常大的一种方式。

可以提供一个 flex 值。如果指定了该值（且非 null），该列将参与在所有非弹性列完成尺寸设置后剩余空间的分配。

## 构造函数

### new

```dart
const IntrinsicColumnWidth({double? flex})
```

基于固有尺寸创建一个列宽。

此尺寸计算算法开销非常大。

`flex` 参数指定了在布局表格时如果有剩余空间，应用于该列的弹性系数。如果 `flex` 为 null（默认值），表格不会为该列分配任何额外空间。
