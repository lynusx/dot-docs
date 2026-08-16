---
title: Gradient
slug: Gradient-class
---

一个二维渐变。

这是一个接口，使得 [LinearGradient]、[RadialGradient] 和 [SweepGradient] 类可以在 [BoxDecoration] 中互换使用。

另请参阅：

- [Gradient](dart-ui/Gradient-class.html)，[dart:ui] 库中的对应类。

## 构造函数

### new

```dart
const Gradient({
  required List<Color> colors,
  List<double>? stops,
  GradientTransform? transform,
})
```

初始化渐变的颜色和 stop 位置。

[colors] 参数必须至少包含两种颜色（其长度在调用 [createShader] 方法之前不会被校验）。

如果指定了 [stops] 参数，其条目数必须与 [colors] 相同（同样在调用 [createShader] 方法之前不会被校验）。

[transform] 参数可用于**仅**对渐变本身进行变换，而不旋转画布本身或画布上的其他几何图形。例如，假设未对 [Canvas] 应用其他旋转或透视变换，`GradientRotation(math.pi/4)` 会使 [SweepGradient] 从 6 点钟方向（而非 3 点钟方向）开始绘制。如果为 null，则不应用任何变换。

## 静态方法

### lerp

```dart
Gradient? lerp(Gradient? a, Gradient? b, double t)
```

在两个 [Gradient] 之间进行线性插值。

如果 `b` 不为 null，则优先使用 `b` 的 [lerpTo] 方法；如果 `b` 为 null 或其 [lerpTo] 返回 null，则改用 `a` 的 [lerpFrom] 方法。如果两者都返回 null，则在 `t == 0.5` 之前返回 `a`，之后返回 `b`。

{@macro dart.ui.shadow.lerp}

## 实例属性

### colors

渐变在每个 stop 位置应呈现的颜色。

如果 [stops] 不为 null，此列表的长度必须与 [stops] 相同。

此列表必须至少包含两种颜色（否则就不能称为渐变）。

### stops

一个取值范围为 0.0 到 1.0 的列表，表示沿渐变方向的各个分数位置。

如果不为 null，此列表的长度必须与 [colors] 相同。

如果第一个值不是 0.0，则会隐式添加一个位置为 0.0、颜色与 [colors] 中第一个颜色相同的 stop。

如果最后一个值不是 1.0，则会隐式添加一个位置为 1.0、颜色与 [colors] 中最后一个颜色相同的 stop。

[stops] 列表中的值必须按升序排列。如果列表中某个值小于其前一个值，则该值会被视为与前一个值相等。

如果 stops 为 null，则会隐式生成一组均匀分布的 stop，第一个 stop 位于 0.0，最后一个位于 1.0。

### transform

应用于渐变的变换（如果有的话）。

此变换是在画布已有的其他变换之上额外附加的，但它本身不会为画布添加任何变换。

## 实例方法

### createShader

```dart
Shader createShader(Rect rect, {TextDirection? textDirection})
```

为此渐变创建一个 [Shader]，用于填充给定的矩形。

如果该渐变的配置依赖文本方向（例如使用 [AlignmentDirectional] 对象而非 [Alignment] 对象），则 `textDirection` 参数不能为 null。

该 shader 的变换将根据此渐变的 [transform] 来解析。

### fromColor

```dart
Gradient fromColor(Color color)
```

返回此渐变的一个副本，其中所有 [colors] 都被替换为给定的 `color`。

渐变的几何形状（例如 [stops] 以及子类特有的位置信息）会被保留，因此结果会呈现为单一的 `color`。这在需要将纯色表示为渐变时很有用，例如在使用 [lerp] 对颜色和渐变进行插值时。

子类应重写此方法，以保留自身的几何形状。基类的实现返回一个 [LinearGradient]；这已经足够，因为颜色统一的渐变无论其几何形状如何都会呈现为纯色。

### lerpFrom

```dart
Gradient? lerpFrom(Gradient? a, double t)
```

从另一个 [Gradient] 向 `this` 进行线性插值。

在子类中实现此方法时，如果该类无法从 `a` 插值，应返回 null。在这种情况下，[lerp] 会转而尝试 `a` 的 [lerpTo] 方法。

如果 `a` 为 null，此方法不得返回 null。基类的实现方式是转而调用 [scale]。

`t` 参数表示在时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等效的值）；1.0 表示插值已完成，返回 `this`（或与 `this` 等效的值）；介于两者之间的值表示插值处于 `a` 与 `this` 之间时间线上的相应位置。插值可以外推到 0.0 和 1.0 之外，因此负值和大于 1.0 的值也是合法的（例如 [Curves.elasticInOut] 这类曲线就很容易生成这样的值）。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

请不要直接调用此方法，而应使用 [Gradient.lerp]。

### lerpTo

```dart
Gradient? lerpTo(Gradient? b, double t)
```

从 `this` 向另一个 [Gradient] 进行线性插值。

如果 `b` 的 [lerpTo] 不知道如何处理此类，就会调用此方法。

在子类中实现此方法时，如果该类无法插值到 `b`，应返回 null。在这种情况下，[lerp] 会改用默认行为。

如果 `b` 为 null，此方法不得返回 null。基类的实现方式是转而调用 [scale]。

`t` 参数表示在时间线上的位置：0.0 表示插值尚未开始，返回 `this`（或与 `this` 等效的值）；1.0 表示插值已完成，返回 `b`（或与 `b` 等效的值）；介于两者之间的值表示插值处于 `this` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 和 1.0 之外，因此负值和大于 1.0 的值也是合法的（例如 [Curves.elasticInOut] 这类曲线就很容易生成这样的值）。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

请不要直接调用此方法，而应使用 [Gradient.lerp]。

### scale

```dart
Gradient scale(double factor)
```

返回一个新渐变，其属性按给定因子缩放。

因子为 0.0（或更小）时，得到的渐变变体应不可见；任意两个相差极小（epsilon）的因子，乍看之下应几乎没有区别。由此可知，随时间将渐变的因子从 1.0 缩放到 0.0，应使渐变平滑地消失。

通常这与从 null 进行插值（使用 [lerp]）的效果相同。

### withOpacity

```dart
Gradient withOpacity(double opacity)
```

返回一个新的 [Gradient]，其中每种颜色都被设置为给定的不透明度。
</content>
