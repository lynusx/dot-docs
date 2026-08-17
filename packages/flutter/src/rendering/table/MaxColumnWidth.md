---
title: MaxColumnWidth
slug: MaxColumnWidth-class
---

将列的尺寸设为两个列宽规格中较大的那个。

举例来说，要让一列的宽度为容器宽度的 10% 或 100px 中较大的那个，可以这样使用：

const MaxColumnWidth(const FixedColumnWidth(100.0), FractionColumnWidth(0.1))

两个规格都会被求值，因此如果其中任一规格开销较大，此操作的开销也会较大。

## 构造函数

### new

```dart
const MaxColumnWidth(TableColumnWidth a, TableColumnWidth b)
```

创建一个取两个其他列宽中较大值的列宽。

## 实例属性

### a

此列宽度的一个下界。

### b

此列宽度的另一个下界。
