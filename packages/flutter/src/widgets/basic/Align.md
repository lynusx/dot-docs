---
title: Align
slug: Align-class
---

一个在自身范围内对齐其子组件、并可选择根据子组件大小调整自身大小的组件。

例如，要将一个盒子对齐到右下角，你可以给这个盒子传入一个比子组件自然大小更大的紧约束（tight constraint），并将 alignment 设为 [Alignment.bottomRight]。

{@youtube 560 315 https://www.youtube.com/watch?v=g2E7yl3MwMk}

如果该组件的尺寸受到约束，且 [widthFactor] 和 [heightFactor] 均为 null，那么它会尽可能地大。如果某个维度不受约束，且对应的尺寸因子为 null，那么该组件在该维度上会与子组件大小一致。如果某个尺寸因子不为 null，那么该组件在对应维度上的尺寸就是子组件该维度尺寸与该因子的乘积。例如，如果 widthFactor 为 2.0，那么该组件的宽度将始终是其子组件宽度的两倍。

{@tool snippet}

本示例中的 [Align] 组件使用了 [Alignment] 中定义的一个常量 [Alignment.topRight]，将 [FlutterLogo] 放置在父级蓝色 [Container] 的右上角。

![A blue square container with the Flutter logo in the top right corner.](https://flutter.github.io/assets-for-api-docs/assets/widgets/align_constant.png)

```dart
Center(
  child: Container(
    height: 120.0,
    width: 120.0,
    color: Colors.blue[50],
    child: const Align(
      alignment: Alignment.topRight,
      child: FlutterLogo(
        size: 60,
      ),
    ),
  ),
)
```

{@end-tool}

## 工作原理

[alignment] 属性描述了 `child` 坐标系中的一个点，以及该组件坐标系中的另一个点。[Align] 组件会定位 `child`，使这两个点重合。

{@tool snippet}

以下示例中使用的 [Alignment] 定义了两个点：

- ([FlutterLogo] 宽度的 0.2 * 一半 + [FlutterLogo] 宽度的一半, [FlutterLogo] 高度的 0.6 * 一半 + [FlutterLogo] 高度的一半) = (36.0, 48.0)，位于 [FlutterLogo] 的坐标系中。
- ([Align] 宽度的 0.2 * 一半 + [Align] 宽度的一半, [Align] 高度的 0.6 * 一半 + [Align] 高度的一半) = (72.0, 96.0)，位于 [Align] 组件（蓝色区域）的坐标系中。

[Align] 组件会定位 [FlutterLogo]，使这两个点重合。在这个示例中，[FlutterLogo] 的左上角将被放置在距 [Align] 组件左上角 (72.0, 96.0) - (36.0, 48.0) = (36.0, 48.0) 的位置。

![A blue square container with the Flutter logo positioned according to the Alignment specified above. A point is marked at the center of the container for the origin of the Alignment coordinate system.](https://flutter.github.io/assets-for-api-docs/assets/widgets/align_alignment.png)

```dart
Center(
  child: Container(
    height: 120.0,
    width: 120.0,
    color: Colors.blue[50],
    child: const Align(
      alignment: Alignment(0.2, 0.6),
      child: FlutterLogo(
        size: 60,
      ),
    ),
  ),
)
```

{@end-tool}

{@tool snippet}

以下示例中使用的 [FractionalOffset] 定义了两个点：

- (0.2 * [FlutterLogo] 的宽度, 0.6 * [FlutterLogo] 的高度) = (12.0, 36.0)，位于 [FlutterLogo] 的坐标系中。
- (0.2 * [Align] 的宽度, 0.6 * [Align] 的高度) = (24.0, 72.0)，位于 [Align] 组件（蓝色区域）的坐标系中。

[Align] 组件会定位 [FlutterLogo]，使这两个点重合。在这个示例中，[FlutterLogo] 的左上角将被放置在距 [Align] 组件左上角 (24.0, 72.0) - (12.0, 36.0) = (12.0, 36.0) 的位置。

与上面例子中以中心为原点的 [Alignment] 坐标系不同，[FractionalOffset] 类使用的坐标系以 [Container] 的左上角为原点。

![A blue square container with the Flutter logo positioned according to the FractionalOffset specified above. A point is marked at the top left corner of the container for the origin of the FractionalOffset coordinate system.](https://flutter.github.io/assets-for-api-docs/assets/widgets/align_fractional_offset.png)

```dart
Center(
  child: Container(
    height: 120.0,
    width: 120.0,
    color: Colors.blue[50],
    child: const Align(
      alignment: FractionalOffset(0.2, 0.6),
      child: FlutterLogo(
        size: 60,
      ),
    ),
  ),
)
```

{@end-tool}

另请参阅：

- [AnimatedAlign]，它会在给定时长内平滑地为 [alignment] 的变化添加动画效果。
- [CustomSingleChildLayout]，它使用一个委托（delegate）来控制单个子组件的布局。
- [Center]，它与 [Align] 相同，只是 [alignment] 始终固定为 [Alignment.center]。
- [FractionallySizedBox]，它根据自身大小的一个比例来调整子组件的大小，并根据 [Alignment] 值定位子组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Align({
  Key? key,
  AlignmentGeometry alignment = Alignment.center,
  double? widthFactor,
  double? heightFactor,
  Widget? child,
})
```

创建一个对齐组件。

alignment 默认为 [Alignment.center]。

## 实例属性

### alignment

如何对齐子组件。

[Alignment] 的 x 和 y 值分别控制水平和垂直方向的对齐方式。x 值为 -1.0 表示子组件的左边缘与父组件的左边缘对齐，而 x 值为 1.0 表示子组件的右边缘与父组件的右边缘对齐。其他值按线性方式进行插值（和外插）。例如，值为 0.0 表示子组件的中心与父组件的中心对齐。

另请参阅：

- [Alignment]，其中有更多细节，以及一些用于常见位置的便捷常量。
- [AlignmentDirectional]，它的水平坐标方向取决于 [TextDirection]。

### heightFactor

如果非 null，则将其高度设为子组件高度乘以该因子的结果。

该值可以大于也可以小于 1.0，但必须为非负数。

### widthFactor

如果非 null，则将其宽度设为子组件宽度乘以该因子的结果。

该值可以大于也可以小于 1.0，但必须为非负数。
