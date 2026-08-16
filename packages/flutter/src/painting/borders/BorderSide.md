---
title: BorderSide
slug: BorderSide-class
---

盒子边框的一条边。

一个 [Border] 由四个 [BorderSide] 对象组成：[Border.top]、[Border.left]、[Border.right] 和 [Border.bottom]。

将 [BorderSide.width] 设为 0.0 会呈现为发丝线；更详细的说明参见 [BorderSide.width]。

{@tool snippet}
此示例展示了如何通过 [BoxDecoration] 和 [Border]，在 [Container] 中使用 [BorderSide] 对象来装饰 [Text]。在此例中，文本上方有一条浅蓝色的粗条，下方有一条深蓝色的粗条。

```dart
Container(
  padding: const EdgeInsets.all(8.0),
  decoration: BoxDecoration(
    border: Border(
      top: BorderSide(width: 16.0, color: Colors.lightBlue.shade50),
      bottom: BorderSide(width: 16.0, color: Colors.lightBlue.shade900),
    ),
  ),
  child: const Text('Flutter in the sky', textAlign: TextAlign.center),
)
```

{@end-tool}

另请参阅：

- [Border]，它使用 [BorderSide] 对象表示各条边。
- [BoxDecoration]，它可选地接受一个 [Border] 对象。
- [TableBorder]，与 [Border] 类似，但多了两条边（[TableBorder.horizontalInside] 和 [TableBorder.verticalInside]），两者同样是 [BorderSide] 对象。

## 构造函数

### new

```dart
const BorderSide({
  Color color = const Color(0xFF000000),
  double width = 1.0,
  BorderStyle style = BorderStyle.solid,
  double strokeAlign = strokeAlignInside,
})
```

创建一条边框边。

默认情况下，边框宽度为 1.0 逻辑像素，样式为纯黑实线。

## 静态属性

### none

一条不会被渲染的黑色发丝线边框。

### strokeAlignCenter

边框绘制在边框路径的中心，[BorderSide.width] 的一半在路径内侧，另一半在路径外侧。

这是一个用于 [strokeAlign] 的常量。

### strokeAlignInside

边框完全绘制在边框路径内侧。

这是一个用于 [strokeAlign] 的常量。

这是 [strokeAlign] 的默认值。

### strokeAlignOutside

边框绘制在边框路径外侧。

这是一个用于 [strokeAlign] 的常量。

## 静态方法

### canMerge

```dart
bool canMerge(BorderSide a, BorderSide b)
```

判断给定的两个 [BorderSide] 是否可以用 [BorderSide.merge] 合并。

如果两条边中有一条或两条的宽度为零且样式为 [BorderStyle.none]，或者两条边的颜色和样式均相同，则可以合并。

### lerp

```dart
BorderSide lerp(BorderSide a, BorderSide b, double t)
```

在两条边框边之间进行线性插值。

{@macro dart.ui.shadow.lerp}

### merge

```dart
BorderSide merge(BorderSide a, BorderSide b)
```

创建一个 [BorderSide]，表示给定两个 [BorderSide] 相加的结果。

仅当 [canMerge] 对这两条边返回 true 时，调用此方法才有效。

如果其中一条边的宽度为零且样式为 [BorderStyle.none]，则按原样返回另一条边。如果两条边的宽度均为零且样式均为 [BorderStyle.none]，则返回 [BorderSide.none]。

## 实例属性

### color

此边框边的颜色。

### strokeAlign

[OutlinedBorder] 或 [Border] 中，描边相对于 [BorderSide] 的位置。

取值通常介于 -1.0（[strokeAlignInside]，内侧边框，默认值）到 1.0（[strokeAlignOutside]，外侧边框）之间，且没有边界限制（例如 -2.0 这样的值虽不常见，但也是允许的）。值为 0（[strokeAlignCenter]）时，边框会居中绘制在组件边缘上。

设为 [strokeAlignInside] 时，描边完全绘制在组件内部。对于 [strokeAlignCenter] 和 [strokeAlignOutside]，可以在外层组件中使用类似 [Container.clipBehavior] 的属性对其进行裁剪。如果 [Container.decoration] 带有边框，容器可能会将 [width] 计入额外的内边距：

- [strokeAlignInside] 提供完整 [width] 大小的内边距。
- [strokeAlignCenter] 提供半个 [width] 大小的内边距。
- [strokeAlignOutside] 提供零内边距，因为描边完全绘制在外侧。

[toPaint] 不会遵循此属性（因为 [Paint] 对象无法表示它）；使用 [BorderSide] 对象的类在绘制边框时，应通过适当地扩大或缩小其区域来自行实现此属性的效果。

{@tool dartpad}
此示例展示了 [strokeAlign] 应用于各种形状的边框时如何影响绘制效果的动画。

** See code in examples/api/lib/painting/borders/border_side.stroke_align.0.dart **
{@end-tool}

### strokeInset

无 setter
获取位于 [BorderSide] 内侧的描边宽度大小。

例如，当 [strokeAlign] 为 -1 时返回 [width]，为 0 时返回 [width] 的一半，为 1 时返回 0。

### strokeOffset

无 setter
描边的偏移量，已考虑描边对齐方式。

例如，当 [strokeAlign] 为 -1 时返回描边 [width] 的负值，为 0 时返回 0，为 -1 时返回 [width]（原文如此）。

### strokeOutset

无 setter
获取位于 [BorderSide] 外侧的描边宽度大小。

例如，当 [strokeAlign] 为 -1 时返回 0，为 0 时返回 [width] 的一半，为 1 时返回 [width]。

### style

此边框边的样式。

要省略某条边，请将 [style] 设为 [BorderStyle.none]。这样会跳过该边框的绘制，但该边框仍具有 [width]。

### width

此边框边的宽度，单位为逻辑像素。

将宽度设为 0.0 会呈现为发丝线边框，即边框宽度为一个物理像素。发丝线渲染在路径与像素发生多次重叠时会走捷径，因此渲染速度更快，但可能会重复命中像素，导致结果略深或略浅。

要完全省略边框，请将 [style] 设为 [BorderStyle.none]。

## 实例方法

### copyWith

```dart
BorderSide copyWith({
  Color? color,
  double? width,
  BorderStyle? style,
  double? strokeAlign,
})
```

创建此边框的副本，并用给定的值替换相应字段。

### scale

```dart
BorderSide scale(double t)
```

创建此边框边描述的副本，并按因子 `t` 缩放宽度。

`t` 参数表示乘数，即从"无"到 `this` 插值过程中的时间轴位置：0.0 表示返回的对象应为此对象的空变体，1.0 表示不做任何改变、返回 `this`（或与 `this` 等价的对象），其他值则表示应将该对象乘以 `t`。负值按零处理。

由于宽度为零的边框通常会渲染成发丝线，而不是完全没有边框，因此因子为零的情况会被特殊处理，改为将样式设为 [BorderStyle.none]。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

### toPaint

```dart
Paint toPaint()
```

创建一个 [Paint] 对象，若用它来为一条线描边，将按此边框的样式绘制该线条。

[strokeAlign] 属性不会体现在 [Paint] 中；使用方必须通过适当地扩大或缩小其区域来自行实现该效果。

并非所有边框都使用此方法绘制边框边。例如，非统一的矩形 [Border] 具有斜切边角，因此会以填充形状而非描边的方式绘制其边框边。
