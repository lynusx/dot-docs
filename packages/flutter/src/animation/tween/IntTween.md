---
title: IntTween
slug: IntTween-class
---

两个整数之间的插值，结果会进行四舍五入。

此类专门针对 [Tween<int>] 进行插值，通过在给定的起始值和结束值之间插值，再将结果四舍五入为最接近的整数，使其适用于整数类型。

这是使用整数能实现的、最接近线性补间动画（Tween）的近似方式。可与 [StepTween] 和 [Tween<double>] 对比。

在调用 [lerp] 或 [transform] 之前，必须先将 [begin] 和 [end] 的值设置为非空值。

如需了解如何使用插值对象，请参阅 [Tween]。

## 构造函数

### new

```dart
IntTween({T? begin, T? end})
```

创建一个整数补间动画。

在此补间动画首次使用之前，[begin] 和 [end] 属性必须为非空值，但如果这些值稍后再填充，构造函数的参数可以为 null。
