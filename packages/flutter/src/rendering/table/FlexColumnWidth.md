---
title: FlexColumnWidth
slug: FlexColumnWidth-class
---

Sizes the column by taking a part of the remaining space once all the other columns have been laid out.

For example, if two columns have a [FlexColumnWidth], then half the space will go to one and half the space will go to the other.

This is a cheap way to size a column.

## 构造函数

### new

```dart
const FlexColumnWidth([double value = 1.0])
```

Creates a column width based on a fraction of the remaining space once all the other columns have been laid out.

## 实例属性

### value
The fraction of the remaining space once all the other columns have been laid out that this column should occupy.

