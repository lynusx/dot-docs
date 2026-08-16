---
title: Transform
slug: Transform-class
---

一个在绘制其子组件之前应用变换的组件。

与 [RotatedBox]（在布局之前应用旋转）不同，该对象是在绘制之前才应用变换的，这意味着在计算该组件的子组件（以及该组件自身）占用多少空间时，不会将该变换考虑在内。

{@youtube 560 315 https://www.youtube.com/watch?v=9z_YNlRlWfA}

{@tool snippet}

这个示例对一个包含文字的橙色盒子进行旋转和倾斜，同时将其右上角固定在原始位置。

```dart
ColoredBox(
  color: Colors.black,
  child: Transform(
    alignment: Alignment.topRight,
    transform: Matrix4.skewY(0.3)..rotateZ(-math.pi / 12.0),
    child: Container(
      padding: const EdgeInsets.all(8.0),
      color: const Color(0xFFE8581C),
      child: const Text('Apartment for rent!'),
    ),
  ),
)
```

{@end-tool}

另请参阅：

- [RotatedBox]，在布局阶段而不仅仅是绘制阶段旋转子组件。
- [FractionalTranslation]，对子组件应用一个相对于子组件自身尺寸的平移。
- [FittedBox]，根据给定的 [BoxFit] 规则来缩放和定位子组件以适配父组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Transform({
  Key? key,
  required Matrix4 transform,
  Offset? origin,
  AlignmentGeometry? alignment,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

创建一个对其子组件应用变换的组件。

### flip

```dart
Transform.flip({
  Key? key,
  bool flipX = false,
  bool flipY = false,
  Offset? origin,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

创建一个围绕该组件中心点对其子组件进行镜像的组件。

如果 `flipX` 为 true，子组件会被水平翻转。默认为 false。

如果 `flipY` 为 true，子组件会被垂直翻转。默认为 false。

如果两者都为 true，子组件会同时被垂直和水平翻转，等价于旋转 180 度。

{@tool snippet}

这个示例将文字水平翻转。

```dart
Transform.flip(
  flipX: true,
  child: const Text('Horizontal Flip'),
)
```

{@end-tool}

### rotate

```dart
Transform.rotate({
  Key? key,
  required double angle,
  Offset? origin,
  AlignmentGeometry? alignment = Alignment.center,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

创建一个使用绕中心旋转来变换其子组件的组件。

`angle` 参数以顺时针弧度给出旋转角度。

{@tool snippet}

这个示例将一个包含文字的橙色盒子绕其中心旋转十五度。

```dart
Transform.rotate(
  angle: -math.pi / 12.0,
  child: Container(
    padding: const EdgeInsets.all(8.0),
    color: const Color(0xFFE8581C),
    child: const Text('Apartment for rent!'),
  ),
)
```

{@end-tool}

另请参阅：

- [RotationTransition]，在给定时长内平滑地为旋转变化添加动画。

### scale

```dart
Transform.scale({
  Key? key,
  double? scale,
  double? scaleX,
  double? scaleY,
  Offset? origin,
  AlignmentGeometry? alignment = Alignment.center,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

创建一个沿二维平面缩放其子组件的组件。

`scaleX` 参数提供 `x` 轴的缩放倍数，`scaleY` 参数提供 `y` 轴的缩放倍数。两者都可以省略，此时对应轴的缩放系数默认为 1.0。

为方便起见，如果要对子组件进行等比缩放，可以使用 `scale` 参数，而不必分别提供 `scaleX` 和 `scaleY`。

`scale`、`scaleX`、`scaleY` 中至少要有一个非空。如果提供了 `scale`，则另外两个必须为 null；同样，如果没有提供 `scale`，则另外两个中必须提供一个。

[alignment] 用于控制缩放的原点；默认情况下，原点是盒子的中心。

{@tool snippet}

这个示例将一个包含文字的橙色盒子缩小，使其每个维度都变为原来的一半。

```dart
Transform.scale(
  scale: 0.5,
  child: Container(
    padding: const EdgeInsets.all(8.0),
    color: const Color(0xFFE8581C),
    child: const Text('Bad Idea Bears'),
  ),
)
```

{@end-tool}

另请参阅：

- [ScaleTransition]，在给定时长内平滑地为缩放变化添加动画。

### translate

```dart
Transform.translate({
  Key? key,
  required Offset offset,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  Widget? child,
})
```

创建一个使用平移来变换其子组件的组件。

`offset` 参数指定平移量。

{@tool snippet}

这个示例将银色的子组件向下移动十五个像素。

```dart
Transform.translate(
  offset: const Offset(0.0, 15.0),
  child: Container(
    padding: const EdgeInsets.all(8.0),
    color: const Color(0xFF7F7F7F),
    child: const Text('Quarter'),
  ),
)
```

{@end-tool}

## 实例属性

### alignment

相对于盒子尺寸而言的原点对齐方式。

当该属性和 [origin] 都为 null 时，原点为该渲染对象的左上角。对于某些构造函数，此字段的默认值为 null，对于其他构造函数则为 [Alignment.center]。

这等价于根据盒子的尺寸来设置原点。如果与 [origin] 同时指定，两者都会生效。

如果 [Directionality.of] 返回 [TextDirection.ltr]，[AlignmentDirectional.centerStart] 值等同于 [Alignment.x] 值为 `-1.0` 的 [Alignment]；如果 [Directionality.of] 返回 [TextDirection.rtl]，则等同于 `1.0`。类似地，如果 [Directionality.of] 返回 [TextDirection.ltr]，[AlignmentDirectional.centerEnd] 等同于 [Alignment.x] 值为 `1.0` 的 [Alignment]；如果 [Directionality.of] 返回 [TextDirection.rtl]，则等同于 `-1.0`。

### filterQuality

以位图操作方式应用变换时所使用的滤镜质量。

{@template flutter.widgets.Transform.optional.FilterQuality}
如果 [filterQuality] 为 null，变换会通过重新渲染子组件来应用；否则它会控制应用于子组件位图渲染结果的 [ImageFilter.matrix] 的质量。
{@endtemplate}

### origin

应用矩阵变换所在坐标系的原点，该原点是相对于 [alignment] 给出的点来描述的。

设置 origin 等价于用一个平移来对变换矩阵做共轭。提供该属性只是为了方便。

该偏移量是在任何 [alignment] 变换之外额外施加的，因此在下面这个示例中，子组件会绕其自身中心旋转，因为 [Transform.rotate] 中的 [alignment] 默认为 [Alignment.center]：

```dart
Transform.rotate(
  angle: math.pi,
  child: Container(
   width: 150.0,
   height: 150.0,
   color: Colors.blue,
 ),
)
```

但是，在下面这个示例中，[origin] 偏移量是在 `alignment` 之后应用的，因此子组件会绕其右下角旋转：

```dart
Transform.rotate(
  angle: math.pi,
  origin: const Offset(75.0, 75.0),
  child: Container(
   width: 150.0,
   height: 150.0,
   color: Colors.blue,
 ),
)
```

### transform

绘制期间用于变换子组件的矩阵。

### transformHitTests

是否将已注册的命中（hits）变换到子组件最终所在的坐标系中。

当为 `true` 时，父组件边界内的命中坐标会被变换，以匹配子组件经过平移、旋转、缩放或倾斜等任何变换后在视觉上出现的位置。

当为 `false` 时，命中坐标不会被变换，这可能导致点击相对于子组件的视觉位置注册在不同的位置。

**重要提示：** 即使 [transformHitTests] 为 true，子组件也无法接收父组件边界之外的事件。命中测试总是从 [RenderBox.hitTest] 中父组件自身的边界检查开始。如果指针位于父组件边界之外，[RenderBox.hitTestChildren] 不会被调用，子组件也不会被纳入命中测试的考量。

对于需要在其父组件原始边界之外也能被点击的交互元素，可以考虑：

- 扩大父组件的边界，使其涵盖变换后的子组件。
- 使用 [OverlayEntry] 或 [OverlayPortal] 将该组件放置在 [Overlay] 中。
- 重新调整组件层级结构。

{@tool snippet}
这个示例展示了一个被放大的 `Container`。尽管它在视觉上显得更大，但点击操作只会在父组件 `SizedBox` 原始的 100x100 区域内被注册。

```dart
Center(
  child: SizedBox(
    width: 100.0,
    height: 100.0,
    child: Transform.scale(
      scale: 2.0,
      child: GestureDetector(
        onTap: () => debugPrint('Tapped!'),
        child: const ColoredBox(
          color: Colors.purple,
        ),
      ),
    ),
  ),
)
```

{@end-tool}

默认为 true。
