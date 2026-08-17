---
title: BoxConstraints
slug: BoxConstraints-class
---

用于 [RenderBox] 布局的不可变布局约束。

当且仅当以下所有关系都成立时，[Size] 才满足 [BoxConstraints]：

- [minWidth] <= [Size.width] <= [maxWidth]
- [minHeight] <= [Size.height] <= [maxHeight]

约束本身必须满足以下关系：

- 0.0 <= [minWidth] <= [maxWidth] <= [double.infinity]
- 0.0 <= [minHeight] <= [maxHeight] <= [double.infinity]

[double.infinity] 是每个约束的合法取值。

## 盒模型布局

Flutter 框架中的渲染对象由单次遍历的布局模型完成布局：先沿渲染树向下传递约束，再沿渲染树向上传递具体的几何信息。

对于盒（box），约束就是 [BoxConstraints]。如本文所述，它由四个数值组成：最小宽度 [minWidth]、最大宽度 [maxWidth]、最小高度 [minHeight] 和最大高度 [maxHeight]。

盒的几何信息由 [Size] 组成，该 [Size] 必须满足上述约束。

每个 [RenderBox]（为盒式组件提供布局模型的对象）都从其父级接收 [BoxConstraints]，然后对每个子级进行布局，最后选取一个满足 [BoxConstraints] 的 [Size]。

渲染对象对子级的定位与布局是相互独立的。父级通常会用子级的大小来确定其位置。子级并不知道自己的位置，如果其位置发生变化，也不一定会被重新布局或重绘。

## 术语

当某个轴上的最小约束和最大约束相同时，该轴被称为**紧约束（tightly）**。参阅：[ BoxConstraints.tightFor]、[BoxConstraints.tightForFinite]、[tighten]、[hasTightWidth]、[hasTightHeight]、[isTight]。

最小约束为 0.0 的轴是**松约束（loose）**（无论最大约束为何；如果最大约束也是 0.0，那么该轴同时满足紧约束和松约束）。参阅：[BoxConstraints.loose]、[loosen]。

最大约束不为无限的轴是**有界（bounded）**的。参阅：[hasBoundedWidth]、[hasBoundedHeight]。

最大约束为无限的轴是**无界（unbounded）**的。如果一个轴是紧约束的无限（即最小约束和最大约束都为无限），则该轴是**扩展（expanding）**的。参阅：[BoxConstraints.expand]。

**最小**约束为无限的轴直接称为**无限（infinite）**（因为按定义，此时最大约束也必然是无限的）。参阅：[hasInfiniteWidth]、[hasInfiniteHeight]。

当一个尺寸满足某个 [BoxConstraints] 描述时，称该尺寸是**受约束（constrained）**的。参阅：[constrain]、[constrainWidth]、[constrainHeight]、[constrainDimensions]、[constrainSizeAndAttemptToPreserveAspectRatio]、[isSatisfiedBy]。

## 构造函数

### new

```dart
const BoxConstraints({
  double minWidth = 0.0,
  double maxWidth = double.infinity,
  double minHeight = 0.0,
  double maxHeight = double.infinity,
})
```

使用给定的约束创建盒约束。

### expand

```dart
const BoxConstraints.expand({double? width, double? height})
```

创建可扩展以填充另一个盒约束的盒约束。

如果给定了 width 或 height，约束将要求对应维度精确等于给定的值。

### fromViewConstraints

```dart
BoxConstraints.fromViewConstraints(ui.ViewConstraints constraints)
```

创建与给定视图约束相匹配的盒约束。

### loose

```dart
BoxConstraints.loose(Size size)
```

创建禁止尺寸大于给定大小的盒约束。

### tight

```dart
BoxConstraints.tight(Size size)
```

创建仅被给定大小满足的盒约束。

### tightFor

```dart
const BoxConstraints.tightFor({double? width, double? height})
```

创建要求给定宽度或高度的盒约束。

另请参阅：

- [BoxConstraints.tightForFinite]，与此类似，但它不是在值非空时保持紧约束，而是在值不为无限时保持紧约束。

### tightForFinite

```dart
const BoxConstraints.tightForFinite({
  double width = double.infinity,
  double height = double.infinity,
})
```

创建要求给定宽度或高度的盒约束，但当它们为无限时除外。

另请参阅：

- [BoxConstraints.tightFor]，与此类似，但它不是在值不为无限时保持紧约束，而是在值非空时保持紧约束。

## 静态方法

### lerp

```dart
BoxConstraints? lerp(BoxConstraints? a, BoxConstraints? b, double t)
```

在两个 BoxConstraints 之间进行线性插值。

如果其中一个为 null，此函数会从一个所有字段均为 0.0 的 [BoxConstraints] 对象开始插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### biggest

无 setter
满足约束的最大尺寸。

### flipped

无 setter
宽度约束和高度约束互换后的盒约束。

### hasBoundedHeight

无 setter
是否存在最大高度的上界。

另请参阅：

- [hasBoundedWidth]，水平轴上的等价属性。
- [hasInfiniteHeight]，描述最小高度约束是否为无限。

### hasBoundedWidth

无 setter
是否存在最大宽度的上界。

另请参阅：

- [hasBoundedHeight]，垂直轴上的等价属性。
- [hasInfiniteWidth]，描述最小宽度约束是否为无限。

### hasInfiniteHeight

无 setter
高度约束是否为无限。

这样的约束用于表示某个盒应尽可能变大以匹配其他约束（此处为垂直方向）。如果约束为无限，那么在能用它推导出 [RenderBox.size] 的 [Size] 之前，必须先对其施加其他（非无限的）约束（即 [enforce]），或者对其进行紧化（即 [tighten]）。

另请参阅：

- [hasInfiniteWidth]，水平轴上的等价属性。
- [hasBoundedHeight]，描述最大高度约束是否有限。

### hasInfiniteWidth

无 setter
宽度约束是否为无限。

这样的约束用于表示某个盒应尽可能变大以匹配其他约束（此处为水平方向）。如果约束为无限，那么在能用它推导出 [RenderBox.size] 的 [Size] 之前，必须先对其施加其他（非无限的）约束（即 [enforce]），或者对其进行紧化（即 [tighten]）。

另请参阅：

- [hasInfiniteHeight]，垂直轴上的等价属性。
- [hasBoundedWidth]，描述最大宽度约束是否有限。

### hasTightHeight

无 setter
是否恰好只有一个高度值满足该约束。

### hasTightWidth

无 setter
是否恰好只有一个宽度值满足该约束。

### isNormalized

override
无 setter
返回该对象的约束是否已归一化。当最小值小于或等于对应的最大值时，约束即为已归一化。

例如，一个 minWidth 为 100.0、maxWidth 为 90.0 的 BoxConstraints 对象就不是已归一化的。

BoxConstraints 上的大多数 API 都要求约束已归一化，在未归一化时行为未定义。在调试模式下，许多这类 API 会在约束未归一化时触发断言。

### isTight

override
无 setter
是否恰好只有一个尺寸满足该约束。

### maxHeight

满足约束的最大高度。

可能为 [double.infinity]。

### maxWidth

满足约束的最大宽度。

可能为 [double.infinity]。

### minHeight

满足约束的最小高度。

### minWidth

满足约束的最小宽度。

### smallest

无 setter
满足约束的最小尺寸。

## 实例方法

### constrain

```dart
Size constrain(Size size)
```

返回既满足约束、又尽可能接近给定尺寸的尺寸。

另请参阅：

- [constrainDimensions]，对分别给定的宽度和高度应用相同的算法。

### constrainDimensions

```dart
Size constrainDimensions(double width, double height)
```

返回既满足约束、又尽可能接近给定宽度和高度的尺寸。

如果已经有了一个 [Size]，请优先使用 [constrain]，它直接对 [Size] 应用相同的算法。

### constrainHeight

```dart
double constrainHeight([double height = double.infinity])
```

返回既满足约束、又尽可能接近给定高度的高度。

### constrainSizeAndAttemptToPreserveAspectRatio

```dart
Size constrainSizeAndAttemptToPreserveAspectRatio(Size size)
```

返回一个尝试按以下顺序满足以下条件的尺寸：

- 该尺寸必须满足此约束。
- 返回尺寸的宽高比与给定尺寸的宽高比匹配。
- 在仍等于或小于给定尺寸的前提下，返回的尺寸尽可能大。

### constrainWidth

```dart
double constrainWidth([double width = double.infinity])
```

返回既满足约束、又尽可能接近给定宽度的宽度。

### copyWith

```dart
BoxConstraints copyWith({
  double? minWidth,
  double? maxWidth,
  double? minHeight,
  double? maxHeight,
})
```

创建此盒约束的副本，并用给定的字段值替换原有字段。

### deflate

```dart
BoxConstraints deflate(EdgeInsetsGeometry edges)
```

返回按给定边缘尺寸缩小后的新盒约束。

### enforce

```dart
BoxConstraints enforce(BoxConstraints constraints)
```

返回在满足给定约束的同时、尽可能接近原始约束的新盒约束。

### heightConstraints

```dart
BoxConstraints heightConstraints()
```

返回高度约束不变、但宽度不受约束的盒约束。

### isSatisfiedBy

```dart
bool isSatisfiedBy(Size size)
```

给定的尺寸是否满足该约束。

### loosen

```dart
BoxConstraints loosen()
```

返回移除了最小宽度和最小高度要求的新盒约束。

### normalize

```dart
BoxConstraints normalize()
```

返回一个已 [isNormalized] 的盒约束。

返回的 [maxWidth] 至少与 [minWidth] 一样大。类似地，返回的 [maxHeight] 至少与 [minHeight] 一样大。

### tighten

```dart
BoxConstraints tighten({double? width, double? height})
```

返回一个新的盒约束，其宽度和/或高度在遵守原始盒约束的前提下，被紧化为尽可能接近给定的宽度和高度。

### widthConstraints

```dart
BoxConstraints widthConstraints()
```

返回宽度约束不变、但高度不受约束的盒约束。

## 操作符

### %

```dart
BoxConstraints operator %(double value)
```

计算每个约束参数对给定值取余的结果。

### *

```dart
BoxConstraints operator *(double factor)
```

按给定的系数缩放每个约束参数。

### /

```dart
BoxConstraints operator /(double factor)
```

按给定系数的倒数缩放每个约束参数。

### ~/

```dart
BoxConstraints operator ~/(double factor)
```

按给定系数的倒数缩放每个约束参数，并四舍五入到最接近的整数。
</content>
