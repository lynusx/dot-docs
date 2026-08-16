---
title: Decoration
slug: Decoration-class
---

对盒子装饰（应用于 [Rect] 的装饰）的描述。

此类为所有装饰提供了抽象接口。具体示例请参见 [BoxDecoration]。

要实际绘制一个 [Decoration]，请使用 [createBoxPainter] 方法获取一个 [BoxPainter]。[Decoration] 对象可以在多个盒子间共享；[BoxPainter] 对象可以缓存资源，以加快在特定表面上的绘制速度。

## 构造函数

### new

```dart
const Decoration()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 静态方法

### lerp

```dart
Decoration? lerp(Decoration? a, Decoration? b, double t)
```

在两个 [Decoration] 之间进行线性插值。

此方法会尝试分别在 `b` 和 `a` 上使用 [lerpFrom] 和 [lerpTo] 来求解。若两个值无法直接插值，则通过 null 进行插值（在 `t == 0.5` 处）。

{@macro dart.ui.shadow.lerp}

## 实例属性

### isComplex

无 setter
此装饰是否足够复杂，以至于缓存其绘制结果能带来收益。

### padding

无 setter
返回将此装饰应用于带有内容的盒子时应使用的内边距，以避免内容与装饰的边缘重叠。例如，若该装饰在其边缘绘制一个框，则此内边距会返回子组件应内缩的距离，以避免与该框重叠。

这仅适用于具有绝对尺寸的装饰。若所需的内边距会随装饰绘制时的尺寸而变化，此方法将返回不正确的内边距值。

例如，当一个 [BoxDecoration] 使用了 [BoxShape.circle] 时，该内边距不会考虑到：无论盒子的宽高比如何，圆形都会绘制在盒子的中心；它不会提供因宽高比变化而隐含需要的额外内边距。

此 getter 返回的值必须经过解析（使用 [EdgeInsetsGeometry.resolve]）才能得到绝对的 [EdgeInsets]。（例如，[BorderDirectional] 的 [padding] 会返回一个 [EdgeInsetsDirectional]。）

## 实例方法

### createBoxPainter

```dart
BoxPainter createBoxPainter([VoidCallback onChanged])
```

返回一个用于绘制此装饰的 [BoxPainter]。

`onChanged` 参数用于配置 [BoxPainter.onChanged]。若绘制器不太可能发生变化（例如，这是一个确定没有 [DecorationImage] 的 [BoxDecoration]），可以省略此参数。

### debugAssertIsValid

```dart
bool debugAssertIsValid()
```

在调试模式下，若对象的配置无效，则抛出异常；否则返回 true。

此方法应按以下方式使用：

```dart
assert(myDecoration.debugAssertIsValid());
```

### getClipPath

```dart
Path getClipPath(Rect rect, TextDirection textDirection)
```

返回一个描述此装饰外边缘的封闭 [Path]。

默认实现会抛出异常。子类必须重写此实现，以描述当该装饰在带有显式 [Clip] 行为的 [Container] 中使用时应应用的裁剪路径。

另请参阅：

- [Container.clipBehavior]，若已设置，会使用此方法确定要使用的裁剪路径。

### hitTest

```dart
bool hitTest(
  Size size,
  Offset position, {
  TextDirection? textDirection,
})
```

测试在给定大小的矩形上，给定的点是否会被视为命中此装饰。例如，若该装饰只绘制一个圆形，此函数可能在点位于圆内时返回 true，否则返回 false。

装饰可能对 [TextDirection] 敏感，因此应提供 `textDirection` 参数。若已知该装饰不受文本方向影响，则可以省略此参数或将其设为 null。

当 [Decoration] 在 [Container] 或 [DecoratedBox]（[Container] 内部使用的正是它）中绘制时，`textDirection` 参数会（通过 [RenderDecoratedBox] 渲染器）根据环境中的 [Directionality] 自动填充。

### lerpFrom

```dart
Decoration? lerpFrom(Decoration? a, double t)
```

从另一个 [Decoration]（可能属于不同的类）线性插值到 `this`。

在子类中实现此方法时，若此类无法从 `a` 进行插值，应返回 null。此时，[lerp] 会改为尝试调用 `a` 的 [lerpTo] 方法。子类应同时实现 [lerpFrom] 和 [lerpTo]。

建议支持从 null 插值，因为当两个类之间无法互相插值时，[Decoration.lerp] 方法会以此作为兜底方案。

`t` 参数表示时间轴上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等价的对象）；1.0 表示插值已完成，返回 `this`（或与 `this` 等价的对象）；介于两者之间的值表示插值处于 `a` 与 `this` 之间时间轴上的相应位置。插值可以外推超出 0.0 和 1.0 的范围，因此负值和大于 1.0 的值也是合法的（例如用 [Curves.elasticInOut] 等曲线很容易生成这类值）。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

不应直接调用此方法，而应使用 [Decoration.lerp]。

### lerpTo

```dart
Decoration? lerpTo(Decoration? b, double t)
```

从 `this` 线性插值到另一个 [Decoration]（可能属于不同的类）。

若 `b` 的 [lerpFrom] 不知道如何处理此类，则会调用此方法。

在子类中实现此方法时，若此类无法插值到 `b`，应返回 null。此时，[lerp] 会改为应用默认行为。子类应同时实现 [lerpFrom] 和 [lerpTo]。

建议支持插值到 null，因为当两个类之间无法互相插值时，[Decoration.lerp] 方法会以此作为兜底方案。

`t` 参数表示时间轴上的位置：0.0 表示插值尚未开始，返回 `this`（或与 `this` 等价的对象）；1.0 表示插值已完成，返回 `b`（或与 `b` 等价的对象）；介于两者之间的值表示插值处于 `this` 与 `b` 之间时间轴上的相应位置。插值可以外推超出 0.0 和 1.0 的范围，因此负值和大于 1.0 的值也是合法的（例如用 [Curves.elasticInOut] 等曲线很容易生成这类值）。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

不应直接调用此方法，而应使用 [Decoration.lerp]。
