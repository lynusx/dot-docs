---
title: ShapeBorderTween
slug: ShapeBorderTween-class
---

两个 [ShapeBorder] 之间的插值。

此类将 [Tween] 的插值方式特化为使用 [ShapeBorder.lerp]。

## 构造函数

### new

```dart
ShapeBorderTween({super.begin, super.end})
```

创建一个 [ShapeBorder] 补间动画（tween）。

[begin] 和 [end] 属性可以为 null；有关 null 处理的语义，请参阅 [ShapeBorder.lerp]。

## 实例方法

### lerp

```dart
ShapeBorder? lerp(double t)
```

override
返回此补间动画在给定动画时钟值处的取值。
