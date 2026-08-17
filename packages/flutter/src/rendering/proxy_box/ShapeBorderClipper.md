---
title: ShapeBorderClipper
slug: ShapeBorderClipper-class
---

一个按 [ShapeBorder] 外部路径进行裁剪的 [CustomClipper]。

## 构造函数

### new

```dart
const ShapeBorderClipper({
  required ShapeBorder shape,
  TextDirection? textDirection,
})
```

创建一个 [ShapeBorder] 裁剪器。

如果 [shape] 依赖文本方向（例如它是用 "start" 和 "end" 而非 "left" 和 "right" 来表达的），则必须提供非 null 的 [textDirection] 参数。如果该边框在绘制自身时不需要文本方向，则该参数可以为 null。

## 实例属性

### shape

此裁剪器裁剪其外部路径所依据的形状边框。

### textDirection

用于获取 [shape] 外部路径的文本方向。

[ShapeBorder] 的形态可能依赖文本方向（例如在形状起始处带有一个"凹陷"）。

## 实例方法

### getClip

```dart
Path getClip(Size size)
```

重写
返回 [shape] 的外部路径作为裁剪区域。
