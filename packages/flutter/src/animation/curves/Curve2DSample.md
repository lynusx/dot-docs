---
title: Curve2DSample
slug: Curve2DSample-class
---

一个用于保存二维参数曲线采样点的类，其中包含曲线在参数值 [t] 处的 [value]（即 X、Y 坐标）。

另请参阅：

- [Curve2D.generateSamples]，用于生成此类型的采样点。
- [Curve2D]，一条将 double 类型参数映射为二维位置的参数曲线。

## 构造函数

### new

```dart
const Curve2DSample(double t, Offset value)
```

创建一个保存采样点的对象；用于配合 [Curve2D] 的子类使用。

## 实例属性

### t

此采样点沿曲线的参数位置。

### value

曲线在参数值 [t] 处的取值（即 X、Y 坐标）。
