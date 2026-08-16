---
title: EdgeInsetsGeometry
slug: EdgeInsetsGeometry-class
---

[EdgeInsets] 的基类，支持感知文本方向的解析。

此类型的属性或参数，既可以接受使用 [EdgeInsets.fromLTRB] 及其变体创建的类，也可以接受使用 [EdgeInsetsDirectional.fromSTEB] 及其变体创建的类。

若要将一个类型不确定的 [EdgeInsetsGeometry] 对象转换为 [EdgeInsets] 对象，调用 [resolve] 方法即可。

另请参阅：

- [Padding]，一个使用 [EdgeInsetsGeometry] 来描述边距的组件。

## 构造函数

### new

```dart
const EdgeInsetsGeometry()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

### all

```dart
const EdgeInsetsGeometry.all(double value)
```

创建一个四周偏移量均为 `value` 的边距对象。

### directional

```dart
const EdgeInsetsGeometry.directional({
  double start,
  double end,
  double top,
  double bottom,
})
```

创建一个仅指定值非零的 [EdgeInsetsDirectional]。

### fromLTRB

```dart
const EdgeInsetsGeometry.fromLTRB(
  double left,
  double top,
  double right,
  double bottom,
)
```

根据左、上、右、下四个偏移量创建 [EdgeInsets]。

### fromSTEB

```dart
const EdgeInsetsGeometry.fromSTEB(
  double start,
  double top,
  double end,
  double bottom,
)
```

根据 start、top、end、bottom 四个偏移量创建 [EdgeInsetsDirectional]。

### fromViewPadding

```dart
EdgeInsetsGeometry.fromViewPadding(
  ui.ViewPadding padding,
  double devicePixelRatio,
)
```

创建与给定视图内边距相匹配的 [EdgeInsets]。

如果你需要在某个组件的上下文中获取当前的系统内边距或视图边距，建议使用 [MediaQuery.paddingOf] 来获取这些值，而不是直接使用 [FlutterView] 中的值，这样才能在数值发生变化时收到通知。

### only

```dart
const EdgeInsetsGeometry.only({
  double left,
  double right,
  double top,
  double bottom,
})
```

创建一个仅指定值非零的 [EdgeInsets]。

### symmetric

```dart
const EdgeInsetsGeometry.symmetric({double vertical, double horizontal})
```

创建一个垂直方向和水平方向偏移量对称的 [EdgeInsets]。

## 静态属性

### infinity

一个各方向偏移量均为无穷大的 [EdgeInsetsGeometry]。

可用作 [clamp] 的无穷大上界。

### zero

一个各方向偏移量均为零的 [EdgeInsets]。

## 静态方法

### lerp

```dart
EdgeInsetsGeometry? lerp(
  EdgeInsetsGeometry? a,
  EdgeInsetsGeometry? b,
  double t,
)
```

在两个 [EdgeInsetsGeometry] 对象之间进行线性插值。

如果其中一个为 null，此函数将从 [EdgeInsets.zero] 开始插值，结果对象的类型与非空参数相同。

如果对同一类型（[EdgeInsets] 或 [EdgeInsetsDirectional]）的两个对象应用 [lerp]，将返回该类型的对象（尽管类型系统中不会体现这一点）；否则，将返回一个表示两者组合的对象。该对象可以通过 [resolve] 转换为具体的 [EdgeInsets]。

{@macro dart.ui.shadow.lerp}

## 实例属性

### collapsedSize

no setter
此 [EdgeInsets] 在内部为空时所占据的尺寸。

### flipped

no setter
一个将 top 与 bottom、left 与 right、start 与 end 分别互换后的 [EdgeInsetsGeometry]。

### horizontal

no setter
水平方向上的总偏移量。

### isNonNegative

no setter
是否每个维度都是非负的。

### vertical

no setter
垂直方向上的总偏移量。

## 实例方法

### add

```dart
EdgeInsetsGeometry add(EdgeInsetsGeometry other)
```

返回两个 [EdgeInsetsGeometry] 对象之和。

如果你确定要相加的是两个 [EdgeInsets] 对象或两个 [EdgeInsetsDirectional] 对象，建议改用 `+` 运算符，它总是返回与操作数相同类型的对象，且类型标注也相应正确。

如果对同一类型（[EdgeInsets] 或 [EdgeInsetsDirectional]）的两个对象应用 [add]，将返回该类型的对象（尽管类型系统中不会体现这一点）；否则，将返回一个表示两者组合的对象。该对象可以通过 [resolve] 转换为具体的 [EdgeInsets]。

### along

```dart
double along(Axis axis)
```

给定方向上的总偏移量。

### clamp

```dart
EdgeInsetsGeometry clamp(
  EdgeInsetsGeometry min,
  EdgeInsetsGeometry max,
)
```

返回一个新的 [EdgeInsetsGeometry] 对象，其所有值都大于或等于 `min`，且小于或等于 `max`。

### deflateSize

```dart
Size deflateSize(Size size)
```

返回一个新的尺寸，该尺寸比给定尺寸在水平方向和垂直方向上分别小对应方向的内缩量。

如果参数小于 [collapsedSize]，则得到的尺寸将具有负的维度。

另请参阅：

- [EdgeInsets.deflateRect]，用于收缩 [Rect] 而非 [Size]（对于 [EdgeInsetsDirectional]，需要先调用 [resolve] 来确定 start 和 end 分别对应 left 还是 right）。
- [inflateSize]，用于膨胀 [Size] 而非收缩它。

### inflateSize

```dart
Size inflateSize(Size size)
```

返回一个新的尺寸，该尺寸比给定尺寸在水平方向和垂直方向上分别大对应方向的内缩量。

另请参阅：

- [EdgeInsets.inflateRect]，用于膨胀 [Rect] 而非 [Size]（对于 [EdgeInsetsDirectional]，需要先调用 [resolve] 来确定 start 和 end 分别对应 left 还是 right）。
- [deflateSize]，用于收缩 [Size] 而非膨胀它。

### resolve

```dart
EdgeInsets resolve(TextDirection? direction)
```

将此实例转换为使用字面坐标的 [EdgeInsets]（即 `left` 坐标明确表示距左侧的距离，`right` 坐标明确表示距右侧的距离）。

另请参阅：

- [EdgeInsets]，对它调用此方法是空操作（返回自身）。
- [EdgeInsetsDirectional]，它会根据 `direction` 参数翻转水平方向。

### subtract

```dart
EdgeInsetsGeometry subtract(EdgeInsetsGeometry other)
```

返回两个 [EdgeInsetsGeometry] 对象之差。

如果你确定是对两个 [EdgeInsets] 对象或两个 [EdgeInsetsDirectional] 对象执行此操作，建议改用二元中缀 `-` 运算符，它总是返回与操作数相同类型的对象，且类型标注也相应正确。

如果对同一类型（[EdgeInsets] 或 [EdgeInsetsDirectional]）的两个对象应用 [subtract]，将返回该类型的对象（尽管类型系统中不会体现这一点）；否则，将返回一个表示两者组合的对象。该对象可以通过 [resolve] 转换为具体的 [EdgeInsets]。

此方法返回的结果，与对参数取负（使用一元前缀 `-` 运算符或用 `*` 运算符将参数乘以 -1.0）后再应用 [add] 的结果相同。

## 操作符

### %

```dart
EdgeInsetsGeometry operator %(double other)
```

计算每个维度按给定因子取余后的结果。

此运算符返回与操作数相同类型的对象。

对 [EdgeInsets] 和 [EdgeInsetsDirectional] 混合使用此运算符时，可能会得到意料之外的结果。

### *

```dart
EdgeInsetsGeometry operator *(double other)
```

将 [EdgeInsetsGeometry] 对象的每个维度按给定因子缩放。

此运算符返回与操作数相同类型的对象。

### -

```dart
EdgeInsetsGeometry operator -()
```

返回每个维度均取负值后的 [EdgeInsetsGeometry] 对象。

这等同于将该对象乘以 -1.0。

此运算符返回与操作数相同类型的对象。

### /

```dart
EdgeInsetsGeometry operator /(double other)
```

将 [EdgeInsetsGeometry] 对象的每个维度按给定因子相除。

此运算符返回与操作数相同类型的对象。

### ~/

```dart
EdgeInsetsGeometry operator ~/(double other)
```

将 [EdgeInsetsGeometry] 对象的每个维度按给定因子做整除。

此运算符返回与操作数相同类型的对象。

对 [EdgeInsets] 和 [EdgeInsetsDirectional] 混合使用此运算符时，可能会得到意料之外的结果。
</content>
