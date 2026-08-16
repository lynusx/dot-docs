---
title: TextStyleTween
slug: TextStyleTween-class
---

两个 [TextStyle] 之间的插值。

这个类将 [Tween<TextStyle>] 的插值特化为使用 [TextStyle.lerp]。

如果两个样式设置的字段不一致，效果就不会理想。

关于如何使用插值对象的讨论见 [Tween]。

## 构造函数

### new

```dart
TextStyleTween({T? begin, T? end})
```

创建一个文本样式 tween。

[begin] 和 [end] 属性在该 tween 首次使用之前必须非空，但如果这些值将在之后再填入，构造函数的参数可以为 null。

## 实例方法

### lerp

```dart
TextStyle lerp(double t)
```

override
返回该变量在给定动画时钟值下的值。
