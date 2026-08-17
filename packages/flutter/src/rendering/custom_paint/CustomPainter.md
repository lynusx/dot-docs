---
title: CustomPainter
slug: CustomPainter-class
---

[CustomPaint]（widgets 库中）和 [RenderCustomPaint]（rendering 库中）使用的接口。

要实现自定义绘制器，可以继承或实现此接口来定义自定义绘制委托。[CustomPainter] 子类必须实现 [paint] 和 [shouldRepaint] 方法，并可以选择性地实现 [hitTest] 和 [shouldRebuildSemantics] 方法，以及 [semanticsBuilder] 获取器。

每当需要重绘自定义对象时，都会调用 [paint] 方法。

每当提供该类的新实例时，都会调用 [shouldRepaint] 方法，以检查新实例是否真的代表了不同的信息。

{@youtube 560 315 https://www.youtube.com/watch?v=vvI_NUXK00s}

触发重绘最高效的方式是以下两种之一：

- 继承此类，并为 [CustomPainter] 的构造函数提供一个 `repaint` 参数，该对象会在需要重绘时通知其监听器。
- 继承 [Listenable]（例如通过 [ChangeNotifier]）并实现 [CustomPainter]，使对象自身直接提供通知。

无论采用哪种方式，[CustomPaint] 组件或 [RenderCustomPaint] 渲染对象都会监听该 [Listenable]，并在动画每次 tick 时重绘，从而避免流水线中的构建和布局阶段。

当用户与底层渲染对象进行交互时，会调用 [hitTest] 方法，以判断用户是否命中了该对象。

每当自定义对象需要重新构建其语义信息时，都会调用 [semanticsBuilder]。

每当提供该类的新实例时，都会调用 [shouldRebuildSemantics] 方法，以检查新实例是否包含会影响语义树的不同信息。

{@tool snippet}

此示例扩展了 [RadialGradient] 中展示的相同代码，创建了一个绘制天空的自定义绘制器。

```dart
class Sky extends CustomPainter {
  @override
  void paint(Canvas canvas, Size size) {
    final Rect rect = Offset.zero & size;
    const RadialGradient gradient = RadialGradient(
      center: Alignment(0.7, -0.6),
      radius: 0.2,
      colors: <Color>[Color(0xFFFFFF00), Color(0xFF0099FF)],
      stops: <double>[0.4, 1.0],
    );
    canvas.drawRect(
      rect,
      Paint()..shader = gradient.createShader(rect),
    );
  }

  @override
  SemanticsBuilderCallback get semanticsBuilder {
    return (Size size) {
      // Annotate a rectangle containing the picture of the sun
      // with the label "Sun". When text to speech feature is enabled on the
      // device, a user will be able to locate the sun on this picture by
      // touch.
      Rect rect = Offset.zero & size;
      final double width = size.shortestSide * 0.4;
      rect = const Alignment(0.8, -0.9).inscribe(Size(width, width), rect);
      return <CustomPainterSemantics>[
        CustomPainterSemantics(
          rect: rect,
          properties: const SemanticsProperties(
            label: 'Sun',
            textDirection: TextDirection.ltr,
          ),
        ),
      ];
    };
  }

  // Since this Sky painter has no fields, it always paints
  // the same thing and semantics information is the same.
  // Therefore we return false here. If we had fields (set
  // from the constructor) then we would return true if any
  // of them differed from the same fields on the oldDelegate.
  @override
  bool shouldRepaint(Sky oldDelegate) => false;
  @override
  bool shouldRebuildSemantics(Sky oldDelegate) => false;
}
```

{@end-tool}

## 合成与画布的共享

出于性能考虑，组件（更准确地说，是渲染对象）会使用最少数量的 [Canvas] 进行合成。因此，[CustomPainter] 使用的 [Canvas] 可能与其他组件（包括其他 [CustomPaint] 组件）所使用的相同。

这在大多数情况下不会被察觉，除非使用了不常见的 [BlendMode]。例如，尝试使用 [BlendMode.dstOut] 在先前绘制的图像上“打个洞”，可能会擦除超出预期的内容，因为之前的组件已经绘制到了同一个画布上。

为避免此问题，在使用此类混合模式时，可考虑使用 [Canvas.saveLayer] 和 [Canvas.restore]。不过，创建新图层的开销相对较大，应谨慎使用，以避免引入卡顿。

另请参阅：

- [Canvas]，自定义绘制器用于绘制的类。
- [CustomPaint]，使用 [CustomPainter] 的组件，其示例代码展示了如何使用上面的 `Sky` 类。
- [RadialGradient]，其示例代码部分展示了上述示例代码的另一种写法。

## 构造函数

### new

```dart
const CustomPainter({Listenable? repaint})
```

创建一个自定义绘制器。

每当 `repaint` 通知其监听器时，该绘制器就会重绘。

## 实例属性

### semanticsBuilder

无 setter
返回一个函数，用于为此绘制器绘制的图像构建语义信息。

如果返回的函数为 null，此绘制器不会向语义树贡献新的 [SemanticsNode]，与此绘制器对应的 [CustomPaint] 也不会创建语义边界。不过，如果 [CustomPaint] 的子组件不为 null，该子组件仍可能向语义树贡献 [SemanticsNode]。

另请参阅：

- [SemanticsConfiguration.isSemanticBoundary]，它会使新的 [SemanticsNode] 被添加到语义树中。
- [RenderCustomPaint]，它使用此获取器来构建语义信息。

## 实例方法

### addListener

```dart
void addListener(VoidCallback listener)
```

重写
注册一个闭包，在需要重绘时收到通知。

如果构造函数的 `repaint` 参数不为 null，[CustomPainter] 的实现只是将调用转发给该 [Listenable] 上的同名方法。

### hitTest

```dart
bool? hitTest(Offset position)
```

每当对使用此自定义绘制委托的对象执行命中测试时，都会调用此方法。

给定的点相对坐标系与上一次 [paint] 调用相同。

默认行为是：对于背景绘制器，认为所有点均命中；对于前景绘制器，认为没有点命中。

如果给定位置对应绘制图像上应被视为“命中”的一个点，则返回 true；如果对应应被视为在绘制图像之外的一个点，则返回 false；返回 null 表示使用默认行为。

### paint

```dart
void paint(Canvas canvas, Size size)
```

每当该对象需要绘制时都会调用此方法。给定的 [Canvas] 的坐标空间被配置为原点位于该盒子的左上角。盒子的区域大小即为 [size] 参数指定的大小。

绘制操作应保持在给定区域之内。超出边界的图形操作可能会被静默忽略、裁剪，或者不裁剪。有时可能很难保证某个操作一定在边界之内（例如，绘制一个尺寸由用户输入决定的矩形）。在这种情况下，可考虑在 [paint] 开始时调用 [Canvas.clipRect]，以保证之后的所有绘制都只在裁剪区域内进行。

实现时应注意正确配对 [Canvas.save]/[Canvas.saveLayer] 与 [Canvas.restore] 的调用，否则此画布上后续的所有绘制都可能受到影响，可能产生令人啼笑皆非但难以理解的结果。

要在 [Canvas] 上绘制文本，请使用 [TextPainter]。

要在 [Canvas] 上绘制图像：

1. 获取一个 [ImageStream]，例如通过在 [AssetImage] 或 [NetworkImage] 对象上调用 [ImageProvider.resolve]。

2. 每当 [ImageStream] 底层的 [ImageInfo] 对象发生变化时（参见 [ImageStream.addListener]），创建一个新的自定义绘制委托实例，并传入新的 [ImageInfo] 对象。

3. 在绘制委托的 [paint] 方法中，调用 [Canvas.drawImage]、[Canvas.drawImageRect] 或 [Canvas.drawImageNine] 方法绘制 [ImageInfo.image] 对象，并应用 [ImageInfo.scale] 值以获得正确的渲染尺寸。

### removeListener

```dart
void removeListener(VoidCallback listener)
```

重写
从需要重绘时通知的闭包列表中移除先前注册的闭包。

如果构造函数的 `repaint` 参数不为 null，[CustomPainter] 的实现只是将调用转发给该 [Listenable] 上的同名方法。

### shouldRebuildSemantics

```dart
bool shouldRebuildSemantics(covariant CustomPainter oldDelegate)
```

每当向 [RenderCustomPaint] 对象提供自定义绘制委托类的新实例时，或每当使用自定义绘制委托类的新实例创建新的 [CustomPaint] 对象时（这两者实际上是一回事，因为后者是基于前者实现的），都会调用此方法。

如果新实例会导致 [semanticsBuilder] 创建不同的语义信息，则此方法应返回 true，否则应返回 false。

如果该方法返回 false，则 [semanticsBuilder] 的调用可能会被优化掉。

即使 [shouldRebuildSemantics] 会返回 false，[semanticsBuilder] 仍可能被调用。例如，当 [CustomPaint] 首次渲染时，或者当盒子改变大小时，都会调用它。

默认情况下，此方法委托给 [shouldRepaint]，因为在大多数情况下，绘制内容发生变化时语义信息也会随之变化。

### shouldRepaint

```dart
bool shouldRepaint(covariant CustomPainter oldDelegate)
```

每当向 [RenderCustomPaint] 对象提供自定义绘制委托类的新实例时，或每当使用自定义绘制委托类的新实例创建新的 [CustomPaint] 对象时（这两者实际上是一回事，因为后者是基于前者实现的），都会调用此方法。

如果新实例所代表的信息与旧实例不同，则此方法应返回 true，否则应返回 false。

如果该方法返回 false，则 [paint] 调用可能会被优化掉。

即使 [shouldRepaint] 返回 false，[paint] 方法仍可能被调用（例如，如果祖先或后代需要重绘）。也有可能在完全不调用 [shouldRepaint] 的情况下调用 [paint] 方法（例如，如果盒子改变了大小）。

如果自定义委托的绘制函数开销特别大，应尽可能避免重绘，此时 [RepaintBoundary] 或 [RenderRepaintBoundary]（或其他将 [RenderObject.isRepaintBoundary] 设为 true 的渲染对象）可能会有所帮助。

`oldDelegate` 参数永远不会为 null。
