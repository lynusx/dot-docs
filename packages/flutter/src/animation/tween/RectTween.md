---
title: RectTween
slug: RectTween-class
---

两个矩形之间的插值。

此类专门针对 [Tween<Rect>] 进行插值，使用 [Rect.lerp] 实现。

值可以为 null，表示原点处一个尺寸为零的矩形（[Rect.zero]）。

如需了解如何使用插值对象，请参阅 [Tween]。

## 构造函数

### new

```dart
RectTween({T? begin, T? end})
```

创建一个 [Rect] 补间动画（Tween）。

[begin] 和 [end] 属性可以为 null；null 值会被视为左上角的一个空矩形。

## 实例方法

### lerp

```dart
Rect? lerp(double t)
```

重写
返回此变量在给定动画时钟值下的值。
