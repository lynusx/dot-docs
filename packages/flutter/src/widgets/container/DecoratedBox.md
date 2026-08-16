---
title: DecoratedBox
slug: DecoratedBox-class
---

一个在其子组件绘制之前或之后绘制 [Decoration] 的组件。

[Container] 会按边框宽度向内收缩其子组件；而该组件不会这样做。

常与 [BoxDecoration] 搭配使用。

[child] 不会被裁剪。要将子组件裁剪为特定 [ShapeDecoration] 的形状，可以考虑使用 [ClipPath] 组件。

{@tool snippet}

这个示例展示了一个在夜空中绘制月亮的径向渐变：

```dart
const DecoratedBox(
  decoration: BoxDecoration(
    gradient: RadialGradient(
      center: Alignment(-0.5, -0.6),
      radius: 0.15,
      colors: <Color>[
        Color(0xFFEEEEEE),
        Color(0xFF111133),
      ],
      stops: <double>[0.9, 1.0],
    ),
  ),
)
```

{@end-tool}

另请参阅：

- [Ink]，在 [Material] 上绘制 [Decoration]，使 [InkResponse] 和 [InkWell] 的水波纹能够在其上方绘制。
- [DecoratedBoxTransition]，该类对应的版本，会为 [decoration] 属性添加动画。
- [Decoration]，你可以继承它来为 [DecoratedBox] 提供其他效果。
- [CustomPaint]，另一种从组件层绘制自定义效果的方式。
- [DecoratedSliver]，将 [Decoration] 应用到 sliver 上。

## 构造函数

### new

```dart
const DecoratedBox({
  Key? key,
  required Decoration decoration,
  DecorationPosition position = DecorationPosition.background,
  Widget? child,
})
```

创建一个绘制 [Decoration] 的组件。

默认情况下，decoration 绘制在子组件后方。

## 实例属性

### decoration

要绘制的 decoration。

通常为 [BoxDecoration]。

### position

box decoration 应绘制在子组件的后方还是前方。
