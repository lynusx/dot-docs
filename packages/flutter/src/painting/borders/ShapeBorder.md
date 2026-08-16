---
title: ShapeBorder
slug: ShapeBorder-class
---

形状轮廓的基类。

此类负责处理如何将多个边框叠加在一起。子类定义各种具体形状，如圆形（[CircleBorder]）、圆角矩形（[RoundedRectangleBorder]）、连续曲线矩形（[ContinuousRectangleBorder]）或斜切角矩形（[BeveledRectangleBorder]）。

另请参阅：

- [ShapeDecoration]，可与 [DecoratedBox] 搭配使用以展示某种形状。
- [Material]（以及 Material 库中的许多其他组件），接受一个 [ShapeBorder] 来定义其形状。
- [NotchedShape]，描述一种带有缺口的形状。

## 构造函数

### new

```dart
const ShapeBorder()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 静态方法

### lerp

```dart
ShapeBorder? lerp(ShapeBorder? a, ShapeBorder? b, double t)
```

在两个 [ShapeBorder] 之间进行线性插值。

此方法首先尝试正向插值，依次调用 `b.lerpFrom(a, t)` 和 `a.lerpTo(b, t)`。若两者均返回 null，则在反转时间轴上尝试同样的插值，依次调用 `b.lerpTo(a, 1.0 - t)` 和 `a.lerpFrom(b, 1.0 - t)`。若以上方法均返回 null，则在 `t=0.5` 之前返回 `a`，之后返回 `b`。

{@macro dart.ui.shadow.lerp}

## 实例属性

### dimensions

无 setter
以 [EdgeInsets] 表示的此边框各边宽度。

具体来说，这是矩形应内缩的量，以避免绘制内容覆盖边框的重要部分；也是额外边框在绘制前应内缩的量。

例如，可将此值配合 [Padding] 组件使用，按这些边框的大小对一个盒子进行内缩。

无论绘制区域大小如何，都保持固定比例的形状，或根据绘制时给定的尺寸改变渲染方式的形状（例如 [CircleBorder]），无法返回有效的 [dimensions] 信息，因为它们在计算 [dimensions] 时无法得知最终尺寸。

### preferPaintInterior

无 setter
报告是否已实现 [paintInterior]。

若此 getter 返回 true，[ShapeDecoration] 等类会优先使用 [paintInterior]。这么做是为了加快绘制速度：无需先用 [getOuterPath] 计算出形状再用 [Canvas.drawPath] 绘制，而是可以用 [Canvas.drawRect]、[Canvas.drawCircle] 等专用方法直接在 [Canvas] 上绘制。

默认情况下，此 getter 返回 false。

实现了 [paintInterior] 的子类应重写此 getter 使其返回 true。子类仅应在能比 [Canvas.drawPath] 实现更快渲染速度时才重写 [paintInterior]（因此，子类尤其不应在 [paintInterior] 中调用 [Canvas.drawPath]）。

另请参阅：

- [paintInterior]，其 API 文档中有一个示例实现。

## 实例方法

### add

```dart
ShapeBorder? add(ShapeBorder other, {bool reversed = false})
```

尝试创建一个新对象，表示 `this` 边框与 `other` 边框的合并结果。

若无法确定另一个边框的类型，或给定实例无法合理地与此实例相加，则应返回 null。

`operator +` 的实现会使用此方法。

若此对象是 `+` 操作符的右操作数，则 `reversed` 参数为 true；若为左操作数，则为 false。

### getInnerPath

```dart
Path getInnerPath(Rect rect, {TextDirection? textDirection})
```

创建一个描述边框内边缘的 [Path]。

对于同一个 [Rect]，此路径不得与 [getOuterPath] 给出的路径交叉。

若要获得描述边框自身区域的 [Path]，请将返回对象的 [Path.fillType] 设为 [PathFillType.evenOdd]，并用 [Path.addPath] 将 [getOuterPath] 返回的路径添加到此对象中。

若边框存在文本方向依赖（例如以"起始"和"结束"而非"左"和"右"来表达），则必须提供非 null 的 `textDirection` 参数；若边框自行绘制时不需要文本方向，则该参数可为 null。

另请参阅：

- [getOuterPath]，用于创建外边缘的路径。
- [Path.contains]，可判断某个 [Offset] 是否在 [Path] 内。

### getOuterPath

```dart
Path getOuterPath(Rect rect, {TextDirection? textDirection})
```

创建一个描述边框外边缘的 [Path]。

对于同一个 [Rect]，此路径不得与 [getInnerPath] 给出的路径交叉。

若要获得描述边框自身区域的 [Path]，请将返回对象的 [Path.fillType] 设为 [PathFillType.evenOdd]，并用 [Path.addPath] 将 [getInnerPath] 返回的路径添加到此对象中。

若边框存在文本方向依赖（例如以"起始"和"结束"而非"左"和"右"来表达），则必须提供非 null 的 `textDirection` 参数；若边框自行绘制时不需要文本方向，则该参数可为 null。

另请参阅：

- [getInnerPath]，用于创建内边缘的路径。
- [Path.contains]，可判断某个 [Offset] 是否在 [Path] 内。

### lerpFrom

```dart
ShapeBorder? lerpFrom(ShapeBorder? a, double t)
```

从另一个 [ShapeBorder]（可能属于另一个类）线性插值到 `this`。

在子类中实现此方法时，若此类无法从 `a` 进行插值，应返回 null。此时，[lerp] 会在应用默认行为之前尝试其他插值方式。若 `a` 为 null，此方法不得返回 null。

基类的实现通过转交给 [scale] 来处理 `a` 为 null 的情况。

`t` 参数表示时间轴上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的对象）；1.0 表示插值已完成，返回 `this`（或与 `this` 等价的对象）；介于两者之间的值表示插值处于 `a` 与 `this` 之间时间轴上的相应位置。插值可以外推超出 0.0 和 1.0 的范围，因此负值和大于 1.0 的值也是合法的（例如用 [Curves.elasticInOut] 等曲线很容易生成这类值）。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

不应直接调用此方法，而应使用 [ShapeBorder.lerp]。

### lerpTo

```dart
ShapeBorder? lerpTo(ShapeBorder? b, double t)
```

从 `this` 线性插值到另一个 [ShapeBorder]（可能属于另一个类）。

在子类中实现此方法时，若此类无法插值到 `b`，应返回 null。此时，[lerp] 会在应用默认行为之前尝试其他插值方式。若 `b` 为 null，此方法不得返回 null。

基类的实现通过转交给 [scale] 来处理 `b` 为 null 的情况。

`t` 参数表示时间轴上的位置：0.0 表示插值尚未开始，返回 `this`（或与 `this` 等价的对象）；1.0 表示插值已完成，返回 `b`（或与 `b` 等价的对象）；介于两者之间的值表示插值处于 `this` 与 `b` 之间时间轴上的相应位置。插值可以外推超出 0.0 和 1.0 的范围，因此负值和大于 1.0 的值也是合法的（例如用 [Curves.elasticInOut] 等曲线很容易生成这类值）。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

不应直接调用此方法，而应使用 [ShapeBorder.lerp]。

### paint

```dart
void paint(Canvas canvas, Rect rect, {TextDirection? textDirection})
```

在给定的 [Canvas] 上，于给定的 [Rect] 范围内绘制边框。

若边框存在文本方向依赖（例如以"起始"和"结束"而非"左"和"右"来表达），则必须提供非 null 的 `textDirection` 参数；若边框自行绘制时不需要文本方向，则该参数可为 null。

### paintInterior

```dart
void paintInterior(
  Canvas canvas,
  Rect rect,
  Paint paint, {
  TextDirection? textDirection,
})
```

以相应形状绘制画布。

对于 [preferPaintInterior] 方法返回 true 的 [ShapeBorder] 子类，此方法应比使用 [getOuterPath] 提供的路径调用 [Canvas.drawPath] 更快。（若 [preferPaintInterior] 返回 false，则此方法在调试模式下会触发断言，在发布模式下则不执行任何操作。）

当 [Canvas] API 提供了绘制相应形状的专用方法时，子类应当实现此方法。例如，[CircleBorder] 借助此方法调用 [Canvas.drawCircle]，[RoundedRectangleBorder] 借助此方法调用 [Canvas.drawRRect]。

实现此方法的子类必须确保调用 [paintInterior] 在语义上等价于（即渲染出的像素与）用相同的 [Paint] 和 [getOuterPath] 返回的 [Path] 调用 [Canvas.drawPath] 的结果一致，并且还必须重写 [preferPaintInterior] 使其返回 true。

例如，一个绘制矩形的形状可能会这样实现 [getOuterPath]、[paintInterior] 和 [preferPaintInterior]：

```dart
class RectangleBorder extends OutlinedBorder {
  // ...

  @override
  Path getOuterPath(Rect rect, { TextDirection? textDirection }) {
   return Path()
     ..addRect(rect);
  }

  @override
  void paintInterior(Canvas canvas, Rect rect, Paint paint, {TextDirection? textDirection}) {
   canvas.drawRect(rect, paint);
  }

  @override
  bool get preferPaintInterior => true;

  // ...
}
```

当某种形状只能通过路径绘制时，[preferPaintInterior] 必须返回 false。此时，[ShapeDecoration] 等类会缓存 [getOuterPath] 得到的路径，并直接调用 [Canvas.drawPath]。

### scale

```dart
ShapeBorder scale(double t)
```

创建此边框按因子 `t` 缩放后的副本。

通常这意味着缩放边框边的宽度，但也可能包括缩放边框的其他要素，例如 [RoundedRectangleBorder] 的圆角半径。

`t` 参数表示乘数，即从"无"到 `this` 插值过程中的时间轴位置：0.0 表示返回的对象应为此对象的空变体，1.0 表示不做任何改变、返回 `this`（或与 `this` 等价的对象），其他值则表示应将该对象乘以 `t`。允许使用负值，但可能没有实际意义（它们对应于将从此对象到"无"的插值继续外推，超出"无"的范围）。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

另请参阅：

- [BorderSide.scale]，大多数 [ShapeBorder] 子类的实际计算都转交给它完成。

## 操作符

### +

```dart
ShapeBorder operator +(ShapeBorder other)
```

创建一个新边框，由操作符两侧的两个边框组成。

若这两个边框所属的类知道如何将自身相加，则会得到一个新边框，表示这两个边框的智能合并结果（参见 [add]）。否则，会返回一个仅按顺序依次绘制两个边框的对象，左操作数在内侧，右操作数在外侧。
