---
title: Path
slug: Path-class
---

平面上一个复杂的一维子集。

一条路径由若干条子路径和一个*当前点*组成。

子路径由各种类型的线段组成，例如直线、圆弧或贝塞尔曲线。子路径可以是开放的或闭合的，也可以自相交。

闭合子路径根据当前的 [fillType] 围出平面上一个（可能不连续的）区域。

*当前点*初始位于原点。每次向子路径添加一个线段的操作之后，当前点都会更新为该线段的终点。

路径可以使用 [Canvas.drawPath] 在画布上绘制，也可以使用 [Canvas.clipPath] 创建裁剪区域。

## 构造函数

### from

```dart
Path.from(Path source)
```

创建另一个 [Path] 的副本。

此复制操作很快，除非 `source` 路径或此构造函数返回的路径被修改，否则不需要额外内存。

## 静态方法

### combine

```dart
Path combine(PathOperation operation, Path path1, Path path2)
```

按照给定 `operation` 指定的方式组合两条路径。

得到的路径由不重叠的轮廓构成。曲线阶数会尽可能降低，使三次曲线可能转换为二次曲线，二次曲线可能转换为直线。

## 实例属性

### fillType

无设置器（no setter）
决定如何计算此路径的内部区域。

默认值为非零环绕规则，即 [PathFillType.nonZero]。

## 实例方法

### addArc

```dart
void addArc(Rect oval, double startAngle, double sweepAngle)
```

添加一条只含一段圆弧的新子路径，该圆弧沿给定矩形所限定椭圆的边缘，从椭圆上 startAngle 弧度处延伸到 startAngle + sweepAngle 弧度处；0 弧度是椭圆右侧与经过矩形中心的水平线相交的点，正角度沿椭圆顺时针方向增加。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_add_arc.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_add_arc_dark.png#gh-dark-mode-only)

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_add_arc_ccw.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_add_arc_ccw_dark.png#gh-dark-mode-only)

### addOval

```dart
void addOval(Rect oval)
```

添加一条新子路径，由填满给定矩形的椭圆曲线组成。

要添加一个圆，可传入合适的矩形作为 `oval`。可以使用 [Rect.fromCircle] 方便地根据圆心 [Offset] 和半径描述这个圆。

### addPath

```dart
void addPath(Path path, Offset offset, {Float64List? matrix4})
```

将 `path` 的各条子路径（按 `offset` 偏移后）添加到此路径中。

如果指定了 `matrix4`，路径会先按给定的偏移量平移，再按此矩阵进行变换。该矩阵是一个以列主序存储的 4x4 矩阵。

### addPolygon

```dart
void addPolygon(List<Offset> points, bool close)
```

添加一条新子路径，由连接给定各点的一系列线段组成。

如果 `close` 为 `true`，会额外添加一条连接最后一个点和第一个点的线段。

`points` 参数会被解读为相对于原点的偏移量。

### addRRect

```dart
void addRRect(RRect rrect)
```

添加一条新子路径，由构成参数所描述圆角矩形所需的直线和曲线组成。

### addRSuperellipse

```dart
void addRSuperellipse(RSuperellipse rsuperellipse)
```

添加一条新子路径，由构成参数所描述圆角超椭圆所需的曲线组成。

### addRect

```dart
void addRect(Rect rect)
```

添加一条新子路径，由勾勒出给定矩形轮廓的四条直线组成。

### arcTo

```dart
void arcTo(
  Rect rect,
  double startAngle,
  double sweepAngle,
  bool forceMoveTo,
)
```

如果 `forceMoveTo` 参数为 `false`，会添加一条直线段和一段圆弧。

如果 `forceMoveTo` 参数为 `true`，会开始一条只含一段圆弧的新子路径。

无论哪种情况，该圆弧都沿给定矩形所限定椭圆的边缘，从椭圆上 startAngle 弧度处延伸到 startAngle + sweepAngle 弧度处；0 弧度是椭圆右侧与经过矩形中心的水平线相交的点，正角度沿椭圆顺时针方向增加。

当 `forceMoveTo` 为 `false` 时添加的线段，起点为当前点，终点为圆弧的起点。注意，如果 [sweepAngle] 是 $2\pi$ 的倍数（例如 $2\pi$、$4\pi$），此方法不会绘制任何内容。如果需要绘制一个完整的圆或有重叠的圆弧，可用 [addArc] 作为变通方案。

### arcToPoint

```dart
void arcToPoint(
  Offset arcEnd, {
  Radius radius = Radius.zero,
  double rotation = 0.0,
  bool largeArc = false,
  bool clockwise = true,
})
```

追加最多四段带权重的圆锥曲线，共同描述一个半径为 `radius`、旋转角度为 `rotation`（以度为单位、顺时针方向）的椭圆。

第一段曲线从路径的最后一个点开始，最后一段曲线止于 `arcEnd`。这些曲线沿由 `clockwise` 和 `largeArc` 决定的方向延伸，使扫描角度始终小于 360 度。

如果两个半径均为零，或路径的最后一个点就是 `arcEnd`，则会追加一条简单直线。如果两个半径都大于零但太小、不足以描述一段圆弧，则会将半径缩放以适配路径的最后一个点。

### close

```dart
void close()
```

闭合最后一条子路径，效果相当于从当前点到该子路径起点画一条直线。

### computeMetrics

```dart
PathMetrics computeMetrics({bool forceClosed = false})
```

为此路径创建一个 [PathMetrics] 对象，可用于描述路径各轮廓的各种属性。

一个 [Path] 由零个或多个轮廓组成。轮廓由相连的曲线和线段组成，通过 [lineTo]、[cubicTo]、[arcTo]、[quadraticBezierTo] 等方法及其相对版本，以及 [addRect] 等 add* 方法创建。创建一个新 [Path] 时，一旦有任何绘制指令就会开始一条新轮廓，之后每个 [moveTo] 指令都会开始另一条新轮廓。

一个 [PathMetric] 对象描述单条轮廓的属性，例如其长度、是否闭合、路径上特定偏移处的切线向量等，它还提供了一个用于创建子路径的方法：[PathMetric.extractPath]。

计算 [PathMetric] 对象并非无关紧要的操作。此方法返回的 [PathMetrics] 对象是一个惰性的 [Iterable]，只有当迭代器移动到下一个 [PathMetric] 时才会执行计算。想要记忆化此可迭代对象的调用方，可以简单地对此方法的结果调用 [Iterable.toList]。特别是，想了解路径中轮廓数量的调用方，应保存 `path.computeMetrics().length` 的结果，或者使用 `path.computeMetrics().toList()` 以便反复检查长度——因为调用 `Iterable.length` 会遍历整个可迭代对象。

需要特别注意的是，[PathMetrics.length] 是轮廓的*数量*，**不是路径的长度**。要获取路径中某条轮廓的长度，应使用 [PathMetric.length]。

长度为零的轮廓（起点和终点相同，例如 `Path()..lineTo(0, 0)`）不会包含在返回的 [PathMetrics] 中，只有长度为正的轮廓才会有对应的 [PathMetric]。

如果 `forceClosed` 设为 `true`，路径的各轮廓会被当作已闭合来测量，即使它们并未被显式闭合。

### conicTo

```dart
void conicTo(double x1, double y1, double x2, double y2, double w)
```

添加一段贝塞尔曲线，从当前点弯曲延伸到给定点 (x2,y2)，使用控制点 (x1,y1) 和权重 w。如果权重大于 1，该曲线是双曲线；如果权重等于 1，是抛物线；如果小于 1，是椭圆。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_conic_to.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_conic_to_dark.png#gh-dark-mode-only)

### contains

```dart
bool contains(Offset point)
```

测试给定点是否位于此路径内部。（也就是说，如果该路径被用于 [Canvas.clipPath]，此点是否会位于路径的可见部分内。）

`point` 参数会被解读为相对于原点的偏移量。

如果该点在路径内则返回 `true`，否则返回 `false`。

### cubicTo

```dart
void cubicTo(
  double x1,
  double y1,
  double x2,
  double y2,
  double x3,
  double y3,
)
```

添加一段三次贝塞尔曲线，从当前点弯曲延伸到给定点 (x3,y3)，使用控制点 (x1,y1) 和 (x2,y2)。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_cubic_to.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_cubic_to_dark.png#gh-dark-mode-only)

### extendWithPath

```dart
void extendWithPath(
  Path path,
  Offset offset, {
  Float64List? matrix4,
})
```

将 `path` 的各条子路径（按 `offset` 偏移后）添加到此路径中。当前子路径会与 `path` 的第一条子路径连接延伸，必要时用一条 lineTo 将两者连接起来。

如果指定了 `matrix4`，路径会先按给定的 `offset` 平移，再按此矩阵进行变换。该矩阵是一个以列主序存储的 4x4 矩阵。

### getBounds

```dart
Rect getBounds()
```

计算此路径的边界矩形。

一条只包含位于同一条直线上、坐标轴对齐的点的路径不会有面积，因此对这样的路径调用 `Rect.isEmpty` 会返回 `true`。可以考虑改为检查 `rect.width + rect.height > 0.0`，或使用 [computeMetrics] API 来检查路径长度。

对于更复杂的路径，边界可能并不精确。例如，当路径包含一个圆时，用于计算边界的点是该圆隐含的控制点，它们围成一个包住该圆的正方形；如果该圆使用 [transform] 应用了变换，那个正方形也会随之旋转，因此（坐标轴对齐、不旋转的）边界框最终会大大高估该圆实际覆盖的面积。

### lineTo

```dart
void lineTo(double x, double y)
```

添加一条从当前点到给定点的直线段。

### moveTo

```dart
void moveTo(double x, double y)
```

在给定坐标处开始一条新子路径。

### quadraticBezierTo

```dart
void quadraticBezierTo(double x1, double y1, double x2, double y2)
```

添加一段二次贝塞尔曲线，从当前点弯曲延伸到给定点 (x2,y2)，使用控制点 (x1,y1)。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_quadratic_to.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_quadratic_to_dark.png#gh-dark-mode-only)

### relativeArcToPoint

```dart
void relativeArcToPoint(
  Offset arcEndDelta, {
  Radius radius = Radius.zero,
  double rotation = 0.0,
  bool largeArc = false,
  bool clockwise = true,
})
```

追加最多四段带权重的圆锥曲线，共同描述一个半径为 `radius`、旋转角度为 `rotation`（以度为单位、顺时针方向）的椭圆。

路径的最后一个点用 (px, py) 描述。

第一段曲线从路径的最后一个点开始，最后一段曲线止于 `arcEndDelta.dx + px` 和 `arcEndDelta.dy + py`。这些曲线沿由 `clockwise` 和 `largeArc` 决定的方向延伸，使扫描角度始终小于 360 度。

如果两个半径均为零，或 `arcEndDelta.dx` 和 `arcEndDelta.dy` 都为零，则会追加一条简单直线。如果两个半径都大于零但太小、不足以描述一段圆弧，则会将半径缩放以适配路径的最后一个点。

### relativeConicTo

```dart
void relativeConicTo(
  double x1,
  double y1,
  double x2,
  double y2,
  double w,
)
```

添加一段贝塞尔曲线，从当前点弯曲延伸到相对当前点偏移 (x2,y2) 处的点，使用相对当前点偏移 (x1,y1) 处的控制点和权重 w。如果权重大于 1，该曲线是双曲线；如果权重等于 1，是抛物线；如果小于 1，是椭圆。

### relativeCubicTo

```dart
void relativeCubicTo(
  double x1,
  double y1,
  double x2,
  double y2,
  double x3,
  double y3,
)
```

添加一段三次贝塞尔曲线，从当前点弯曲延伸到相对当前点偏移 (x3,y3) 处的点，使用相对当前点偏移 (x1,y1) 和 (x2,y2) 处的控制点。

### relativeLineTo

```dart
void relativeLineTo(double dx, double dy)
```

添加一条从当前点到相对当前点给定偏移处的点的直线段。

### relativeMoveTo

```dart
void relativeMoveTo(double dx, double dy)
```

在相对当前点给定偏移处开始一条新子路径。

### relativeQuadraticBezierTo

```dart
void relativeQuadraticBezierTo(
  double x1,
  double y1,
  double x2,
  double y2,
)
```

添加一段二次贝塞尔曲线，从当前点弯曲延伸到相对当前点偏移 (x2,y2) 处的点，使用相对当前点偏移 (x1,y1) 处的控制点。

### reset

```dart
void reset()
```

清空此 [Path] 对象的所有子路径，使其恢复到刚创建时的状态。*当前点*会被重置为原点。

### shift

```dart
Path shift(Offset offset)
```

返回此路径的一个副本，其中每条子路径的所有线段都按给定的偏移量平移。

### transform

```dart
Path transform(Float64List matrix4)
```

返回此路径的一个副本，其中每条子路径的所有线段都按给定的矩阵进行了变换。
