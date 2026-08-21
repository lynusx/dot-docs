---
title: Ink
slug: Ink-class
---

一个便捷的组件，用于在 [Material] 组件上绘制图像和其他装饰，使 [InkWell] 和 [InkResponse] 的水波纹能渲染在其上方。

由 [InkWell] 和 [InkResponse] 绘制的墨迹波纹（ink splash）和高亮效果，实际上绘制在底层的 [Material] 上，位于绘制在 material 之上的其他组件（例如 [Text] 和 [Icon]）之下。如果在 [Material] 上绘制了一张不透明图像（可能使用 [Container] 或 [DecoratedBox]），这些墨迹效果将不可见，因为它们会被绘制在上方的不透明图形完全遮挡。

此组件会直接在 [Material] 上绘制给定的 [Decoration]，方式与 [InkWell] 和 [InkResponse] 在其上绘制内容的方式相同。这使得水波纹可以绘制在原本不透明的图形之上。

另一种替代方案是在不透明图形上方使用一个 [MaterialType.transparency] material，这样来自 [InkWell] 和 [InkResponse] 的墨迹反馈就会绘制在不透明图形之上的透明 material 上，而不是绘制在底层 [Material] 上、位于不透明图形之下。

## 局限性

此组件受到与 [Material] 文档中所述其他墨迹效果相同的限制。最值得注意的是，[Ink] 组件的位置在 [Material] 对象的生命周期内不得发生变化，除非在位置发生变化的每一帧都派发一次 [LayoutChangedNotification]。这对 [ListView] 等滚动组件是自动完成的，但对于像 [SlideTransition] 这样的动画过渡则不会自动完成。

此外，如果多个 [Ink] 组件在同一 [Material] 的同一位置进行绘制，它们的相对顺序无法保证。这些装饰会按照它们被添加到 material 的顺序进行绘制，通常这与它们在组件树中给出的顺序一致，但在更动态的场景下，这个顺序可能显得有些随机。

<callout-box>

此示例展示了如何让一个 [Material] 组件通过 [Ink] 绘制一个黄色矩形，同时仍能在黄色矩形之上呈现墨迹效果：

```dart
Material(
  color: Colors.teal[900],
  child: Center(
    child: Ink(
      color: Colors.yellow,
      width: 200.0,
      height: 100.0,
      child: InkWell(
        onTap: () { /* ... */ },
        child: const Center(
          child: Text('YELLOW'),
        )
      ),
    ),
  ),
)
```

</callout-box>

<callout-box>

以下示例展示了如何在一个上方带有 [InkWell] 的 [Material] 组件上绘制图像：

```dart
Material(
  color: Colors.grey[800],
  child: Center(
    child: Ink.image(
      image: const AssetImage('cat.jpeg'),
      fit: BoxFit.cover,
      width: 300.0,
      height: 200.0,
      child: InkWell(
        onTap: () { /* ... */ },
        child: const Align(
          alignment: Alignment.topLeft,
          child: Padding(
            padding: EdgeInsets.all(10.0),
            child: Text(
              'KITTEN',
              style: TextStyle(
                fontWeight: FontWeight.w900,
                color: Colors.white,
              ),
            ),
          ),
        )
      ),
    ),
  ),
)
```

</callout-box>

如果想裁剪这个 [Ink.image]，该怎么做？

<callout-box>

直接用裁剪组件包裹 [Ink] 是行不通的，因为负责裁剪的是它将被绘制到的 [Material]。

在这个示例中，图像没有按预期被裁剪。这是因为它被渲染到了 Scaffold body 的 Material 上，而该 Material 并没有被包裹在 [ClipRRect] 中。

{@macro material_ui.dartpad_guide}

{@example /example/lib/ink/ink.image_clip.0.dart#body}

</callout-box>

<callout-box>

一种解决方案是有意用一个 [Material] 包裹 [Ink.image]。这样可以确保图像所绘制的 Material 同时也负责对该内容进行裁剪。

{@macro material_ui.dartpad_guide}

{@example /example/lib/ink/ink.image_clip.1.dart#body}

</callout-box>

另请参阅：

- [Container]，此组件更通用的形式，它自行绘制内容，而不是委托给最近的 [Material] 组件。
- [InkDecoration]，此组件用于在 [Material] 组件上绘制内容所使用的 [InkFeature] 子类。
- [InkWell] 和 [InkResponse]，它们同样绘制在 [Material] 组件上。

## 构造函数

### new

```dart
Ink({
  super.key,
  EdgeInsetsGeometry? padding,
  Color? color,
  Decoration? decoration,
  double? width,
  double? height,
  Widget? child,
})
```

在 [Material] 上绘制一个装饰（可以只是一种简单的颜色）。

[height] 和 [width] 的值包含 [padding]。

`color` 参数是 `decoration: BoxDecoration(color: color)` 的简写形式，这意味着不能同时提供 `color` 和 `decoration` 参数。如果既想要 `color` 又想要 `decoration`，可以将颜色作为 `color` 参数传给 `BoxDecoration`。

如果不打算在此装饰上渲染任何内容，可以考虑改用带有 [BoxDecoration] 的 [Container]。

### image

```dart
Ink.image({
  super.key,
  EdgeInsetsGeometry? padding,
  required ImageProvider image,
  ImageErrorListener? onImageError,
  ColorFilter? colorFilter,
  BoxFit? fit,
  AlignmentGeometry alignment = Alignment.center,
  Rect? centerSlice,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  bool matchTextDirection = false,
  double? width,
  double? height,
  Widget? child,
})
```

创建一个在 [Material] 上显示图像（从 [ImageProvider] 获取）的组件。

此参数是向 [Ink] 构造函数传入一个仅设置了 [BoxDecoration.image] 属性的 [BoxDecoration] 的简写形式。该 [BoxDecoration] 中 [DecorationImage] 的各属性会根据传给此方法的参数进行设置。

如果不打算在此图像上渲染任何内容，可以考虑改用带有 [BoxDecoration.image] 的 [Container]。可以提供 `onImageError` 参数来监听图像解析过程中出现的错误。

`alignment`、`repeat` 和 `matchTextDirection` 参数同样不能为 null，不过它们都有默认值。

有关这些参数含义的说明，请参阅 [paintImage]。

## 实例属性

### child

容器所包含的 [child]。

{@macro flutter.widgets.ProxyWidget.child}

### decoration

绘制在最近的祖先 [Material] 组件上的装饰。

构造函数中提供了一种仅指定纯色的简写方式：设置 `color` 参数而不是 [decoration] 参数。

也可以使用 [Ink.image] 构造函数来提供仅指定图像的简写方式。

### height

应用于 [decoration] 和 [child] 的高度。该高度包含任何 [padding]。

### padding

用于在 [decoration] 内部预留的空白区域。[child]（如果存在）会被放置在这块内边距之内。

此内边距是在 [decoration] 自身固有内边距的基础上额外附加的，参见 [Decoration.padding]。

### width

应用于 [decoration] 和 [child] 的宽度。该宽度包含任何 [padding]。
