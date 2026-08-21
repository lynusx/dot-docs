---
title: Magnifier
slug: Magnifier-class
---

一个 Material 风格的放大镜。

{@macro flutter.widgets.magnifier.intro}

此组件专注于模拟 Material 风格放大镜的 _外观样式_。若需要模拟 Material 放大镜 _行为_ 的组件，请参阅使用了 [Magnifier] 的 [TextMagnifier]。

此组件实现的样式尽可能基于 Android 12 源代码，其余部分则参考了在运行 Android 12 的 Pixel 6 上目测观察的效果。

## 构造函数

### new

```dart
const Magnifier({
  super.key,
  Offset additionalFocalPointOffset = Offset.zero,
  BorderRadius borderRadius = const BorderRadius.all(
    Radius.circular(_borderRadius),
  ),
  Color filmColor = const Color.fromARGB(8, 158, 158, 158),
  List<BoxShadow> shadows = const <BoxShadow>[
    BoxShadow(
      blurRadius: 1.5,
      offset: Offset(0.0, 2.0),
      spreadRadius: 0.75,
      color: Color.fromARGB(25, 0, 0, 0),
    ),
  ],
  Clip clipBehavior = Clip.hardEdge,
  Size size = Magnifier.kDefaultMagnifierSize,
})
```

以 Material 风格创建一个 [RawMagnifier]。

## 静态属性

### kDefaultMagnifierSize

此 [Magnifier] 的默认尺寸。

放大镜的尺寸可以通过构造函数修改；[kDefaultMagnifierSize] 提取自 [Magnifier] 构造函数的默认参数，以便定位器可以依赖它。

### kStandardVerticalFocalPointShift

放大镜应位于焦点上方的垂直距离。

[kStandardVerticalFocalPointShift] 是一个常量值，这样可以确保此 [Magnifier] 的定位使用固定的尺寸，而非估算值。

## 实例属性

### additionalFocalPointOffset

焦点为准确"指向"正确位置所需的额外偏移量。

此值会与 [kStandardVerticalFocalPointShift] 相加，得到实际偏移量。

当放大镜并非指向其正下方的内容时，此属性会很有用。

### borderRadius

此放大镜的边框圆角半径。

放大镜的形状是一个使用此半径的 [RoundedRectangleBorder]。

### clipBehavior

是否以及如何裁剪渲染在放大镜内部的 [shadows]。

默认为 [Clip.hardEdge]。

如果阴影不会绘制在放大图像出现的位置，或者刻意希望如此（例如为了模糊放大图像的边缘），可以使用 [Clip.none]。

详见 [shadows] 中的说明。

### filmColor

用于给此 [Magnifier] 中的图像着色的颜色。

在原生 Android 上，放大镜带有一层近乎透明的灰色着色，以便更好地将镜头内容与背景区分开来。

### shadows

此 [Magnifier] 投射的阴影列表。

如果阴影使用的 [BlurStyle] 会绘制在形状内部，或者阴影带有偏移，建议使用启用裁剪的 [clipBehavior]（例如默认的 [Clip.hardEdge]），否则阴影会遮挡放大镜（阴影绘制在放大镜之上，以避免被包含进放大后的图像中）。

默认情况下，阴影会在垂直方向偏移 2 个逻辑像素，因此建议启用裁剪。

使用 [BlurStyle.outer] 且没有偏移的阴影不需要裁剪；在这种情况下，可以考虑将 [clipBehavior] 设置为 [Clip.none]。

### size

此 [Magnifier] 的 [Size]。

[shadows] 绘制在 [size] 范围之外。
