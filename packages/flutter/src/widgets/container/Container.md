---
title: Container
slug: Container-class
---

一个组合了常见绘制、定位和尺寸调整功能的便捷组件。

{@youtube 560 315 https://www.youtube.com/watch?v=c1xLMaTUWCY}

一个 container 首先用 [padding]（会因 [decoration] 中存在的任何边框而膨胀）包围子组件，然后对内边距之后的范围施加额外的 [constraints]（如果 `width` 或 `height` 非空，会将它们也纳入约束）。随后，container 外围会再包裹一层由 [margin] 描述的额外空白区域。

在绘制期间，container 首先应用给定的 [transform]，然后绘制 [decoration] 以填充内边距之后的范围，接着绘制子组件，最后绘制 [foregroundDecoration]，同样填充内边距之后的范围。

没有子组件的 container 会尝试尽可能地大，除非传入的约束是无界的，此时它会尝试尽可能地小。有子组件的 container 会让自身尺寸匹配子组件。构造函数中的 `width`、`height` 和 [constraints] 参数会覆盖这一默认行为。

默认情况下，container 在所有命中测试中都返回 false。如果指定了 [color] 属性，命中测试会由 [ColoredBox] 处理，后者总是返回 true。如果指定了 [decoration] 或 [foregroundDecoration] 属性，命中测试会由 [Decoration.hitTest] 处理。

## 布局行为

_关于 box 布局模型的介绍，请参阅 [BoxConstraints]。_

由于 [Container] 组合了多个各自具有自身布局行为的其他组件，[Container] 的布局行为略显复杂。

概括来说：[Container] 会依次尝试：遵循 [alignment]、让自身尺寸匹配 [child]、遵循 `width`、`height` 和 [constraints]、扩展以填满父组件、尽可能地小。

更具体地说：

如果该组件没有子组件、没有 `height`、没有 `width`、没有 [constraints]，且父组件提供的是无界约束，那么 [Container] 会尝试尽可能地小。

如果该组件没有子组件、没有 [alignment]，但提供了 `height`、`width` 或 [constraints]，那么 [Container] 会在这些约束与父组件约束的组合限制下，尝试尽可能地小。

如果该组件没有子组件、没有 `height`、没有 `width`、没有 [constraints]、也没有 [alignment]，但父组件提供的是有界约束，那么 [Container] 会扩展以填满父组件提供的约束。

如果该组件有 [alignment]，且父组件提供的是无界约束，那么 [Container] 会尝试让自身尺寸围绕子组件。

如果该组件有 [alignment]，且父组件提供的是有界约束，那么 [Container] 会尝试扩展以填满父组件，然后根据 [alignment] 在自身内部定位子组件。

否则，该组件有 [child]，但没有 `height`、没有 `width`、没有 [constraints]、也没有 [alignment]，此时 [Container] 会将父组件的约束原样传递给子组件，并让自身尺寸匹配子组件。

[margin] 和 [padding] 属性同样会影响布局，具体如这两个属性各自的文档所述（它们的效果只是对上述规则的补充）。[decoration] 可能会隐式地增大 [padding]（例如 [BoxDecoration] 中的边框会计入 [padding]）；参见 [Decoration.padding]。

## 示例

{@tool snippet}
这个示例展示了一个 48x48 的琥珀色正方形（放在一个 [Center] 组件内，以防父组件对 [Container] 应采用的尺寸有自己的想法），并带有外边距，使其与相邻组件保持距离：

![An amber colored container with the dimensions of 48 square pixels.](https://flutter.github.io/assets-for-api-docs/assets/widgets/container_a.png)

```dart
Center(
  child: Container(
    margin: const EdgeInsets.all(10.0),
    color: Colors.amber[600],
    width: 48.0,
    height: 48.0,
  ),
)
```

{@end-tool}

{@tool snippet}

这个示例展示了如何同时使用 [Container] 的多种特性。[constraints] 被设置为在垂直方向上容纳字体大小并留出充足余量，同时在水平方向上扩展以填满父组件。[padding] 用于确保内容和文字之间留有间距。[color] 让盒子呈现蓝色。[alignment] 让 [child] 在盒子中居中。最后，[transform] 对整个装置施加轻微的旋转，以完成整体效果。

![A blue rectangular container with 'Hello World' in the center, rotated slightly in the z axis.](https://flutter.github.io/assets-for-api-docs/assets/widgets/container_b.png)

```dart
Container(
  constraints: BoxConstraints.expand(
    height: Theme.of(context).textTheme.headlineMedium!.fontSize! * 1.1 + 200.0,
  ),
  padding: const EdgeInsets.all(8.0),
  color: Colors.blue[600],
  alignment: Alignment.center,
  transform: Matrix4.rotationZ(0.1),
  child: Text('Hello World',
    style: Theme.of(context)
        .textTheme
        .headlineMedium!
        .copyWith(color: Colors.white)),
)
```

{@end-tool}

另请参阅：

- [AnimatedContainer]，该组件的一个变体，会在属性变化时平滑地进行动画过渡。
- [Border]，其中有一个大量使用 [Container] 的示例。
- [Ink]，在 [Material] 上绘制 [Decoration]，使 [InkResponse] 和 [InkWell] 的水波纹能够在其上方绘制。
- Cookbook：[为容器的属性添加动画](https://docs.flutter.dev/cookbook/animation/animated-container)
- [布局组件目录](https://docs.flutter.dev/ui/widgets/layout)。

## 构造函数

### new

```dart
Container({
  Key? key,
  AlignmentGeometry? alignment,
  EdgeInsetsGeometry? padding,
  Color? color,
  bool isAntiAlias = true,
  Decoration? decoration,
  Decoration? foregroundDecoration,
  double? width,
  double? height,
  BoxConstraints? constraints,
  EdgeInsetsGeometry? margin,
  Matrix4? transform,
  AlignmentGeometry? transformAlignment,
  Widget? child,
  Clip clipBehavior = Clip.none,
})
```

创建一个组合了常见绘制、定位和尺寸调整功能的组件。

`height` 和 `width` 的值包含了内边距在内。

不能同时提供 `color` 和 `decoration` 参数，因为这可能导致 decoration 覆盖绘制在背景色之上。若要提供带有颜色的 decoration，请使用 `decoration: BoxDecoration(color: color)`。

## 实例属性

### alignment

在容器内对齐 [child]。

如果非空，容器会扩展以填满其父组件，并根据给定值在自身内部定位子组件。如果传入的约束是无界的，子组件会改为按其自身尺寸紧密包裹（shrink-wrapped）。

如果 [child] 为空，此属性会被忽略。

另请参阅：

- [Alignment]，一个提供便捷常量的类，通常用于指定 [AlignmentGeometry]。
- [AlignmentDirectional]，与 [Alignment] 类似，但用于指定相对文本方向的对齐方式。

### child

该容器所包含的 [child]。

如果为空，且 [constraints] 为无界或同样为空，容器会扩展以填满其父组件中所有可用空间，除非父组件提供的是无界约束，此时容器会尝试尽可能地小。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

当 [Container.decoration] 非空时的裁剪行为。

默认为 [Clip.none]。如果 [decoration] 为空，则该值必须为 [Clip.none]。

如果要应用裁剪，所提供 decoration 的 [Decoration.getClipPath] 方法必须返回一条裁剪路径（并非所有 decoration 都支持这一点；该方法的默认实现会抛出 [UnsupportedError]）。

### color

在 [child] 后方绘制的颜色。

当背景是纯色时，应优先使用此属性。对于渐变、图片等其他情况，请使用 [decoration] 属性。

如果使用了 [decoration]，此属性必须为空。即使此属性为空，[decoration] 仍有可能绘制背景色。

### constraints

施加到子组件上的额外约束。

构造函数的 `width` 和 `height` 参数会与 `constraints` 参数结合，共同设置此属性。

[padding] 位于约束范围之内。

### decoration

在 [child] 后方绘制的 decoration。

要指定简单的纯色，请使用 [color] 属性。

[child] 不会按 decoration 的形状被裁剪。要将子组件裁剪为特定 [ShapeDecoration] 的形状，可以考虑使用 [ClipPath] 组件。

### foregroundDecoration

在 [child] 前方绘制的 decoration。

### isAntiAlias

{@macro flutter.widgets.ColoredBox.isAntiAlias}

### margin

围绕 [decoration] 和 [child] 的空白区域。

### padding

在 [decoration] 内部预留的空白区域。如果有 [child]，它会被放置在这块内边距区域内。

这份内边距是在 [decoration] 自身固有内边距之外额外附加的；参见 [Decoration.padding]。

### transform

绘制容器之前应用的变换矩阵。

### transformAlignment

如果指定了 [transform]，该属性表示相对于容器尺寸而言的原点对齐方式。

当 [transform] 为空时，此属性的值会被忽略。

另请参阅：

- [Transform.alignment]，由该属性设置。
