---
title: SerialTapCancelDetails
slug: SerialTapCancelDetails-class
---

[GestureSerialTapCancelCallback] 的详情，例如该系列中的点击次数。

另请参阅：

- [SerialTapGestureRecognizer]，将此信息传递给其 [SerialTapGestureRecognizer.onSerialTapCancel] 回调。

## 构造函数

### new

```dart
SerialTapCancelDetails({int count = 1})
```

为 [GestureSerialTapCancelCallback] 创建详情。

`count` 参数必须大于零。

## 实例属性

### count

手势被中断时正在进行的连续点击次数。

此数值与被取消的点击在 [SerialTapDownDetails.count] 中指定的次数相匹配。有关该次数如何报告的更多信息，请参阅该字段。
