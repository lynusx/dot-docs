---
title: Shadow
slug: Shadow-class
---

单个阴影。

多个阴影可以在 [TextStyle] 中叠加使用。

## 构造函数

### new

```dart
const Shadow({
  Color color = const Color(_kColorDefault),
  Offset offset = Offset.zero,
  double blurRadius = 0.0,
})
```

构造一个阴影。

默认阴影是一个偏移为零、模糊为零的黑色阴影。默认阴影应完全被投射它的元素覆盖，因此不可见。

透明度应通过 [color] 的 alpha 值调整。

由于合成多个半透明对象不满足交换律，阴影的先后顺序会影响结果。

## 静态方法

### convertRadiusToSigma

```dart
double convertRadiusToSigma(double radius)
```

将以像素为单位的模糊半径转换为 sigma 值。

参阅 [MaskFilter.blur] 的 sigma 参数。

### lerp

```dart
Shadow? lerp(Shadow? a, Shadow? b, double t)
```

在两个阴影之间进行线性插值。

如果任意一个阴影为空，此函数会从一个颜色与另一个阴影相同、但偏移为零、blurRadius 为零的阴影开始插值。

{@template dart.ui.shadow.lerp}
`t` 参数表示时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的值）；1.0 表示插值已经完成，返回 `b`（或与 `b` 等价的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 到 1.0 的范围之外，因此负值和大于 1.0 的值也是合法的（例如使用 [Curves.elasticInOut] 这类曲线就很容易产生这样的值）。

`t` 的取值通常来自 [Animation\<double\>]，例如 [AnimationController]。
{@endtemplate}

### lerpList

```dart
List<Shadow>? lerpList(List<Shadow>? a, List<Shadow>? b, double t)
```

在两个阴影列表之间进行线性插值。

如果两个列表长度不同，多出的项会与 `null` 进行插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### blurRadius

与阴影形状做卷积的高斯函数的标准差。

### blurSigma

无设置器（no setter）
以 sigma（而非逻辑像素）表示的 [blurRadius]。

参阅 [MaskFilter.blur] 的 sigma 参数。

### color

绘制此阴影时使用的颜色。

阴影是直接合成到底层画布之上的形状，并不代表真实的光学遮挡。

### offset

阴影相对于投射它的元素的位移。

x/y 方向为正的偏移会使阴影向右下方移动，为负则向左上方移动。该偏移是相对于投射它的元素的位置而言的。

## 实例方法

### scale

```dart
Shadow scale(double factor)
```

返回一个新的阴影，其 [offset] 和 [blurRadius] 按给定的系数缩放。

### toPaint

```dart
Paint toPaint()
```

创建与此阴影描述对应的 [Paint] 对象。

[offset] 不会体现在 [Paint] 对象中。要同时体现该效果，应先将形状按 [offset] 平移，再使用此 [Paint] 填充。

此类没有提供禁用阴影的方式，以避免阴影模糊渲染出现不一致——这主要是一种降低测试不稳定性的手段。子类应重写 [toPaint] 来提供这一功能。
