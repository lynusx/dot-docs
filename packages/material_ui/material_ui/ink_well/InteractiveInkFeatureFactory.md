---
title: InteractiveInkFeatureFactory
slug: InteractiveInkFeatureFactory-class
---

对 [InkWell]、[InkResponse] 和 [ThemeData] 所使用的 [InteractiveInkFeature] 构造函数的封装。

交互式墨水特效的实现应提供一个静态常量 `splashFactory`，其值为此类的实例。`splashFactory` 可用于配置 [InkWell]、[InkResponse] 或 [ThemeData]。

另请参阅：

- [InkSplash.splashFactory]
- [InkRipple.splashFactory]

## 构造函数

### new

```dart
const InteractiveInkFeatureFactory()
```

抽象的常量构造函数。此构造函数使子类能够提供常量构造函数，从而可以在常量表达式中使用。

子类应提供一个常量构造函数。

## 实例方法

### create

```dart
InteractiveInkFeature create({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  required Offset position,
  required Color color,
  required TextDirection textDirection,
  bool containedInkWell = false,
  RectCallback? rectCallback,
  BorderRadius? borderRadius,
  ShapeBorder? customBorder,
  double? radius,
  VoidCallback? onRemoved,
})
```

工厂方法。

子类应重写此方法，以返回一个新的 [InteractiveInkFeature] 实例。
