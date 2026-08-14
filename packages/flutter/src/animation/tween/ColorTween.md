---
title: ColorTween
slug: ColorTween-class
---

两种颜色之间的插值。

此类专门针对 [Tween<Color>] 进行插值，使用 [Color.lerp] 实现。

值可以为 null，表示无颜色（这与透明黑色不同，透明黑色由 [Colors.transparent] 表示）。

如需了解如何使用插值对象，请参阅 [Tween]。

## 构造函数

### new

```dart
ColorTween({T? begin, T? end})
```

创建一个 [Color] 补间动画（Tween）。

[begin] 和 [end] 属性可以为 null；null 值会被视为透明。

如果你想实现淡入或淡出透明的效果，我们建议不要将 [Colors.transparent] 作为 [begin] 或 [end] 传入，而应优先使用 null。[Colors.transparent] 指的是透明黑色，因此会淡出或淡入黑色，这通常不是你想要的效果。

## 实例方法

### lerp

```dart
Color? lerp(double t)
```

重写
返回此变量在给定动画时钟值下的值。
