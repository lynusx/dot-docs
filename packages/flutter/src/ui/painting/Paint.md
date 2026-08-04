---
title: Paint
slug: Paint-class
---

A description of the style to use when drawing on a [Canvas].

Most APIs on [Canvas] take a [Paint] object to describe the style to use for that operation.

## 构造函数

### new

```dart
Paint()
```

Constructs an empty [Paint] object with all fields initialized to their defaults.

### from

```dart
Paint.from(Paint other)
```

Constructs a new [Paint] object with the same fields as [other].

Any changes made to the object returned will not affect [other], and changes to [other] will not affect the object returned.

Backends (for example web versus native) may have different performance characteristics. If the code is performance-sensitive, consider profiling and falling back to reusing a single [Paint] object if necessary.

## 实例属性

### blendMode
no setter
A blend mode to apply when a shape is drawn or a layer is composited.

The source colors are from the shape being drawn (e.g. from [Canvas.drawPath]) or layer being composited (the graphics that were drawn between the [Canvas.saveLayer] and [Canvas.restore] calls), after applying the [colorFilter], if any.

The destination colors are from the background onto which the shape or layer is being composited.

Defaults to [BlendMode.srcOver].

See also:

- [Canvas.saveLayer], which uses its [Paint]'s [blendMode] to composite the layer when [Canvas.restore] is called.
- [BlendMode], which discusses the user of [Canvas.saveLayer] with [blendMode].

### color
no setter
The color to use when stroking or filling a shape.

Defaults to opaque black.

See also:

- [style], which controls whether to stroke or fill (or both).
- [colorFilter], which overrides [color].
- [shader], which overrides [color] with more elaborate effects.

This color is not used when compositing. To colorize a layer, use [colorFilter].

### colorFilter
no setter
A color filter to apply when a shape is drawn or when a layer is composited.

See [ColorFilter] for details.

When a shape is being drawn, [colorFilter] overrides [color] and [shader].

### filterQuality
no setter
Controls the performance vs quality trade-off to use when sampling bitmaps, as with an [ImageShader], or when drawing images, as with [Canvas.drawImage], [Canvas.drawImageRect], [Canvas.drawImageNine] or [Canvas.drawAtlas].

Defaults to [FilterQuality.none].

### imageFilter
no setter
The [ImageFilter] to use when drawing raster images.

For example, to blur an image using [Canvas.drawImage], apply an [ImageFilter.blur]:

```dart
void paint(Canvas canvas, Size size) {
  canvas.drawImage(
    _image,
    ui.Offset.zero,
    Paint()..imageFilter = ui.ImageFilter.blur(sigmaX: 0.5, sigmaY: 0.5),
  );
}
```

See also:

- [MaskFilter], which is used for drawing geometry.

### invertColors
no setter
Whether the colors of the image are inverted when drawn.

Inverting the colors of an image applies a new color filter that will be composed with any user provided color filters. This is primarily used for implementing smart invert on iOS.

### isAntiAlias
no setter
Whether to apply anti-aliasing to lines and images drawn on the canvas.

Defaults to true.

### maskFilter
no setter
A mask filter (for example, a blur) to apply to a shape after it has been drawn but before it has been composited into the image.

See [MaskFilter] for details.

### shader
no setter
The shader to use when stroking or filling a shape.

When this is null, the [color] is used instead.

See also:

- [Gradient], a shader that paints a color gradient.
- [ImageShader], a shader that tiles an [Image].
- [colorFilter], which overrides [shader].
- [color], which is used if [shader] and [colorFilter] are null.

### strokeCap
no setter
The kind of finish to place on the end of lines drawn when [style] is set to [PaintingStyle.stroke].

Defaults to [StrokeCap.butt], i.e. no caps.

### strokeJoin
no setter
The kind of finish to place on the joins between segments.

This applies to paths drawn when [style] is set to [PaintingStyle.stroke], It does not apply to points drawn as lines with [Canvas.drawPoints].

Defaults to [StrokeJoin.miter], i.e. sharp corners.

Some examples of joins:

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/miter_4_join.mp4}

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/round_join.mp4}

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/bevel_join.mp4}

The centers of the line segments are colored in the diagrams above to highlight the joins, but in normal usage the join is the same color as the line.

See also:

- [strokeMiterLimit] to control when miters are replaced by bevels when this is set to [StrokeJoin.miter].
- [strokeCap] to control what is drawn at the ends of the stroke.
- [StrokeJoin] for the definitive list of stroke joins.

### strokeMiterLimit
no setter
The limit for miters to be drawn on segments when the join is set to [StrokeJoin.miter] and the [style] is set to [PaintingStyle.stroke]. If this limit is exceeded, then a [StrokeJoin.bevel] join will be drawn instead. This may cause some 'popping' of the corners of a path if the angle between line segments is animated, as seen in the diagrams below.

This limit is expressed as a limit on the length of the miter.

Defaults to 4.0.  Using zero as a limit will cause a [StrokeJoin.bevel] join to be used all the time.

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/miter_0_join.mp4}

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/miter_4_join.mp4}

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/miter_6_join.mp4}

The centers of the line segments are colored in the diagrams above to highlight the joins, but in normal usage the join is the same color as the line.

See also:

- [strokeJoin] to control the kind of finish to place on the joins between segments.
- [strokeCap] to control what is drawn at the ends of the stroke.

### strokeWidth
no setter
How wide to make edges drawn when [style] is set to [PaintingStyle.stroke]. The width is given in logical pixels measured in the direction orthogonal to the direction of the path.

Defaults to 0.0, which correspond to a hairline width.

### style
no setter
Whether to paint inside shapes, the edges of shapes, or both.

Defaults to [PaintingStyle.fill].

