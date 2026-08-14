---
title: StepTween
slug: StepTween-class
---

两个整数之间的插值，结果会向下取整。

此类专门针对 [Tween<int>] 进行插值，通过在给定的起始值和结束值之间插值，再使用 [double.floor] 返回当前的整数部分（丢弃小数部分），使其适用于整数类型。

这样得到的值永远不会大于线性 double 插值得到的等效值。可与 [IntTween] 对比。

在调用 [lerp] 或 [transform] 之前，必须先将 [begin] 和 [end] 的值设置为非空值。

如需了解如何使用插值对象，请参阅 [Tween]。

## 构造函数

### new

```dart
StepTween({T? begin, T? end})
```

创建一个向下取整的 [int] 补间动画（Tween）。

在此补间动画首次使用之前，[begin] 和 [end] 属性必须为非空值，但如果这些值稍后再填充，构造函数的参数可以为 null。
