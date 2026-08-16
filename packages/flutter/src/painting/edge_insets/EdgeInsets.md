---
title: EdgeInsets
slug: EdgeInsets-class
---

一个不可变的偏移量集合，分别对应四个基本方向。

通常用于表示一个盒子四条边各自的偏移量。例如，盒子内部的内边距（padding）就可以用此类来表示。

[EdgeInsets] 类以可视边缘（左、上、右、下）来指定偏移量，这些值不受 [TextDirection] 影响。若要同时支持从左到右和从右到左的布局，可以考虑使用 [EdgeInsetsDirectional]，它以 start、top、end 和 bottom 来表示，其中 start 和 end 会根据 [TextDirection]（通常从环境中的 [Directionality] 获取）来解析。

{@tool snippet}

以下是一些创建 [EdgeInsets] 实例的示例：

四周边距均为典型的 8 像素：

```dart
const EdgeInsets.all(8.0)
```

{@end-tool}
{@tool snippet}

上下边距为 8 像素，水平方向无边距：

```dart
const EdgeInsets.symmetric(vertical: 8.0)
```

{@end-tool}
{@tool snippet}

左侧缩进边距为 40 像素：

```dart
const EdgeInsets.only(left: 40.0)
```

{@end-tool}

另请参阅：

- [Padding]，一个接受 [EdgeInsets] 来描述其边距的组件。
- [EdgeInsetsDirectional]，对于接受 [EdgeInsetsGeometry] 类型的属性和参数，它允许以感知 [TextDirection] 的方式指定水平方向的边距。

## 构造函数

### all

```dart
const EdgeInsets.all(double value)
```

创建一个四周偏移量均为 `value` 的边距对象。

{@tool snippet}

四周边距均为典型的 8 像素：

```dart
const EdgeInsets.all(8.0)
```

{@end-tool}

### fromLTRB

```dart
const EdgeInsets.fromLTRB(
  double left,
  double top,
  double right,
  double bottom,
)
```

根据左、上、右、下四个偏移量创建边距对象。

### fromViewPadding

```dart
EdgeInsets.fromViewPadding(ui.ViewPadding padding, double devicePixelRatio)
```

创建与给定视图内边距相匹配的边距对象。

如果你需要在某个组件的上下文中获取当前的系统内边距或视图边距，建议使用 [MediaQuery.paddingOf] 来获取这些值，而不是直接使用 [FlutterView] 中的值，这样才能在数值发生变化时收到通知。

### fromWindowPadding

```dart
EdgeInsets.fromWindowPadding(ui.ViewPadding padding, double devicePixelRatio)
```

已弃用。将在未来版本的 Flutter 中移除。

请改用 [EdgeInsets.fromViewPadding]。

### only

```dart
const EdgeInsets.only({
  double left = 0.0,
  double top = 0.0,
  double right = 0.0,
  double bottom = 0.0,
})
```

创建一个仅指定值非零的边距对象。

{@tool snippet}

左侧缩进边距为 40 像素：

```dart
const EdgeInsets.only(left: 40.0)
```

{@end-tool}

### symmetric

```dart
const EdgeInsets.symmetric({double vertical = 0.0, double horizontal = 0.0})
```

创建一个垂直方向和水平方向偏移量对称的边距对象。

{@tool snippet}

上下边距为 8 像素，水平方向无边距：

```dart
const EdgeInsets.symmetric(vertical: 8.0)
```

{@end-tool}

## 静态属性

### zero

一个各方向偏移量均为零的 [EdgeInsets]。

## 静态方法

### lerp

```dart
EdgeInsets? lerp(EdgeInsets? a, EdgeInsets? b, double t)
```

在两个 [EdgeInsets] 之间进行线性插值。

如果其中一个为 null，此函数将从 [EdgeInsets.zero] 开始插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### bottom

距底部的偏移量。

### bottomLeft

no setter
一个 Offset，描述矩形的左下角到经此对象内缩后矩形左下角的向量。

### bottomRight

no setter
一个 Offset，描述矩形的右下角到经此对象内缩后矩形右下角的向量。

### flipped

override
no setter
一个上下、左右均互换的 [EdgeInsets]。

### left

距左侧的偏移量。

### right

距右侧的偏移量。

### top

距顶部的偏移量。

### topLeft

no setter
一个 Offset，描述矩形的左上角到经此对象内缩后矩形左上角的向量。

### topRight

no setter
一个 Offset，描述矩形的右上角到经此对象内缩后矩形右上角的向量。

## 实例方法

### copyWith

```dart
EdgeInsets copyWith({
  double? left,
  double? top,
  double? right,
  double? bottom,
})
```

创建此 EdgeInsets 的一个副本，并用给定的新值替换对应字段。

### deflateRRect

```dart
RRect deflateRRect(RRect rect)
```

返回一个按此 [EdgeInsets] 收缩后的新 [RRect]，每个圆角的半径会按对应轴向的内缩量减小（并限制不小于零）。

结果矩形的左、上、右、下边缘会分别按对应的内缩值向内移动。每个圆角半径也会在两个轴向上分别按对应的内缩值缩减，从而在按比例缩放到新尺寸的同时保持圆角的形状。

圆角半径按轴向分别调整，并被限制为非负值。例如，左上角的半径会在水平方向上按 [left] 缩减，在垂直方向上按 [top] 缩减。如果某一方向计算出的结果为负值，则该方向的半径会被限制为零。

另请参阅：

- [inflateRRect]，用于膨胀 [RRect] 而非收缩它。
- [deflateRect]，用于收缩 [Rect] 而非 [RRect]。
- [BorderRadius]，用于定义 [RRect] 的圆角半径。

### deflateRect

```dart
Rect deflateRect(Rect rect)
```

返回一个新的矩形，该矩形在每个方向上都比给定矩形小对应方向的内缩量。具体来说，矩形的左边缘向右移动 [left]，上边缘向下移动 [top]，右边缘向左移动 [right]，下边缘向上移动 [bottom]。

如果参数的 [Rect.size] 小于 [collapsedSize]，则得到的矩形将具有负的尺寸。

另请参阅：

- [deflateSize]，用于收缩 [Size] 而非 [Rect]。
- [inflateRect]，用于膨胀 [Rect] 而非收缩它。

### inflateRRect

```dart
RRect inflateRRect(RRect rect)
```

返回一个按此 [EdgeInsets] 膨胀后的新 [RRect]，每个圆角的半径会按对应轴向的内缩量增大（并限制不小于零）。

结果矩形的左、上、右、下边缘会分别按对应的内缩值向外移动。每个圆角半径也会在两个轴向上分别按对应的内缩值扩大，从而在按比例缩放的同时保持圆角的形状不变。

圆角半径按轴向分别调整，并被限制为非负值。例如，左上角的半径会在水平方向上按 [left] 扩大，在垂直方向上按 [top] 扩大。

另请参阅：

- [deflateRRect]，用于收缩 [RRect] 而非膨胀它。
- [inflateRect]，用于膨胀 [Rect] 而非 [RRect]。
- [BorderRadius]，用于定义 [RRect] 的圆角半径。

### inflateRect

```dart
Rect inflateRect(Rect rect)
```

返回一个新的矩形，该矩形在每个方向上都比给定矩形大对应方向的内缩量。具体来说，矩形的左边缘向左移动 [left]，上边缘向上移动 [top]，右边缘向右移动 [right]，下边缘向下移动 [bottom]。

另请参阅：

- [inflateSize]，用于膨胀 [Size] 而非 [Rect]。
- [deflateRect]，用于收缩 [Rect] 而非膨胀它。

## 操作符

### %

```dart
EdgeInsets operator %(double other)
```

override
计算每个维度按给定因子取余后的结果。

### *

```dart
EdgeInsets operator *(double other)
```

override
将 [EdgeInsets] 的每个维度按给定因子缩放。

### +

```dart
EdgeInsets operator +(EdgeInsets other)
```

返回两个 [EdgeInsets] 之和。

### -

```dart
EdgeInsets operator -(EdgeInsets other)
```

返回两个 [EdgeInsets] 之差。

### -

```dart
EdgeInsets operator -()
```

override
返回每个维度均取负值后的 [EdgeInsets] 对象。

这等同于将该对象乘以 -1.0。

### /

```dart
EdgeInsets operator /(double other)
```

override
将 [EdgeInsets] 的每个维度按给定因子相除。

### ~/

```dart
EdgeInsets operator ~/(double other)
```

override
将 [EdgeInsets] 的每个维度按给定因子做整除。
</content>
