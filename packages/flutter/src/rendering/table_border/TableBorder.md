---
title: TableBorder
slug: TableBorder-class
---

用于 [Table] 组件的边框规格。

这与 [Border] 类似，但额外增加了两条边：行与行之间的内部水平边框，以及列与列之间的内部垂直边框。

各条边由 [BorderSide] 对象表示。

## 构造函数

### new

```dart
const TableBorder({
  BorderSide top = BorderSide.none,
  BorderSide right = BorderSide.none,
  BorderSide bottom = BorderSide.none,
  BorderSide left = BorderSide.none,
  BorderSide horizontalInside = BorderSide.none,
  BorderSide verticalInside = BorderSide.none,
  BorderRadius borderRadius = BorderRadius.zero,
})
```

为表格创建一个边框。

边框的所有边默认为 [BorderSide.none]。

### all

```dart
TableBorder.all({
  Color color = const Color(0xFF000000),
  double width = 1.0,
  BorderStyle style = BorderStyle.solid,
  BorderRadius borderRadius = BorderRadius.zero,
})
```

一个所有边颜色和宽度都相同的统一边框。

各边默认为宽度为 1 个逻辑像素的黑色实线边框。

### symmetric

```dart
const TableBorder.symmetric({
  BorderSide inside = BorderSide.none,
  BorderSide outside = BorderSide.none,
  BorderRadius borderRadius = BorderRadius.zero,
})
```

为表格创建一个边框，其中所有内部边使用相同的样式，所有外部边也使用相同的样式。

## 静态方法

### lerp

```dart
TableBorder? lerp(TableBorder? a, TableBorder? b, double t)
```

在两个表格边框之间进行线性插值。

如果某个边框为 null，则将其视为只有 [BorderSide.none] 边框。

{@macro dart.ui.shadow.lerp}

## 实例属性

### borderRadius

绘制此边框各个角时使用的 [BorderRadius]。

该值也会应用于 [DataTable] 的 [Material]。

### bottom

此边框的底边。

### dimensions

无设置器
此边框各边的宽度，以 [EdgeInsets] 表示。

举例来说，此值可与 [Padding] 组件配合使用，按这些边框的尺寸对一个盒子进行内缩。

### horizontalInside

此边框的水平内部边。

### isUniform

无设置器
此边框的所有边（外部和内部）是否完全相同。统一的边框通常绘制起来更高效。

### left

此边框的左边。

### right

此边框的右边。

### top

此边框的顶边。

### verticalInside

此边框的垂直内部边。

## 实例方法

### paint

```dart
void paint(
  Canvas canvas,
  Rect rect, {
  required Iterable<double> rows,
  required Iterable<double> columns,
})
```

在给定的 [Canvas] 上，围绕给定的 [Rect]，按给定的行和列绘制边框。

统一的边框比更复杂的边框绘制起来更高效。

`rows` 参数指定各行之间的垂直位置，相对于给定的矩形而言。举例来说，如果表格包含两行，每行高度均为 100.0，那么 `rows` 将包含一个值 100.0，即这两行之间的垂直位置（相对于 `rect` 顶边而言）。

`columns` 参数指定各列之间的水平位置，相对于给定的矩形而言。举例来说，如果表格包含两列，每列宽度均为 100.0，那么 `columns` 将包含一个值 100.0，即这两列之间的水平位置（相对于 `rect` 左边而言）。

只有当至少有两列时，才会绘制 [verticalInside] 边框。只有当至少有两行时，才会绘制 [horizontalInside] 边框。水平边框在垂直边框之后绘制。

外部边框（按 [top]、[right]、[bottom]、[left] 的顺序，其中 [left] 在其他边之上）在内部边框之后绘制。

在部分透明边框的情况下，绘制顺序尤其值得注意。

### scale

```dart
TableBorder scale(double t)
```

创建此边框的一个副本，但各边宽度按系数 `t` 进行缩放。

`t` 参数表示乘数，或者说是从"无"到 `this` 插值过程中的时间轴位置：0.0 表示返回的对象应为此对象的空变体，1.0 表示不应用任何变化，返回 `this`（或与 `this` 等效的对象），其他值则表示该对象应乘以 `t`。负值将被视为零处理。

`t` 的值通常来自 [AnimationController] 之类的 [Animation<double>]。

另请参阅：

- [BorderSide.scale]，用于实现此方法。
