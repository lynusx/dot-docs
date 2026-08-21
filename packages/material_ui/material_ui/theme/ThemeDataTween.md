---
title: ThemeDataTween
slug: ThemeDataTween-class
---

两个 [ThemeData] 之间的插值。

此类为 [Tween<ThemeData>] 特化了插值逻辑，调用 [ThemeData.lerp] 方法完成插值。

有关如何使用插值对象的讨论，请参阅 [Tween]。

## 构造函数

### new

```dart
ThemeDataTween({super.begin, super.end})
```

创建一个 [ThemeData] 补间动画（tween）。

在补间动画第一次使用之前，[begin] 和 [end] 属性必须非空；但如果这些值将在之后填充，参数也可以为 null。
