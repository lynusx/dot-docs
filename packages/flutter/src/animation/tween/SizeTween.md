---
title: SizeTween
slug: SizeTween-class
---

两个尺寸之间的插值。

此类专门针对 [Tween<Size>] 进行插值，使用 [Size.lerp] 实现。

值可以为 null，表示 [Size.zero]。

如需了解如何使用插值对象，请参阅 [Tween]。

## 构造函数

### new

```dart
SizeTween({T? begin, T? end})
```

创建一个 [Size] 补间动画（Tween）。

[begin] 和 [end] 属性可以为 null；null 值会被视为一个空尺寸。

## 实例方法

### lerp

```dart
Size? lerp(double t)
```

重写
返回此变量在给定动画时钟值下的值。
