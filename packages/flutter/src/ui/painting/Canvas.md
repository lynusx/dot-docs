---
title: Canvas
slug: Canvas-class
---

用于记录图形操作的接口。

[Canvas] 对象用于创建 [Picture] 对象，而 [Picture] 对象本身又可与 [SceneBuilder] 搭配使用来构建一个 [Scene]。不过在通常使用中，这一切都由框架处理。

每个画布都有一个应用于所有操作的当前变换矩阵。初始时，该变换矩阵是单位变换，可以使用 [translate]、[scale]、[rotate]、[skew] 和 [transform] 方法修改它。

每个画布还有一个应用于所有操作的当前裁剪区域。初始时，该裁剪区域是无限的，可以使用 [clipRect]、[clipRRect] 和 [clipPath] 方法修改它。

可以使用由 [save]、[saveLayer] 和 [restore] 方法管理的栈，来保存和恢复当前的变换和裁剪状态。

## 与 Flutter 框架配合使用

Flutter 框架的 [RendererBinding] 提供了一个创建 [Canvas] 对象的钩子（[RendererBinding.createCanvas]），使测试能够介入场景创建逻辑。在 Flutter 框架的上下文中创建将与 [PictureLayer]（作为 [Scene] 的一部分）配合使用的 [Canvas] 时，应考虑调用 [RendererBinding.createCanvas]，而不是直接调用 [Canvas.new] 构造函数。

在其他场合使用 canvas 生成位图时（例如使用 [Picture.toImage] 生成 PNG 图像），则不适用此建议。

## 构造函数

### new

```dart
Canvas(PictureRecorder recorder, [Rect? cullRect])
```

创建一个画布，用于将图形操作记录到给定的 picture recorder 中。

完全落在给定 `cullRect` 之外的图形操作，可能会被实现丢弃。但如果某个命令部分位于 `cullRect` 内、部分位于外部，实现仍可能绘制到边界之外。要确保给定区域之外的像素被丢弃，可考虑使用 [clipRect]。`cullRect` 是可选的，默认情况下所有操作都会被保留。

要结束记录，需对给定的 recorder 调用 [PictureRecorder.endRecording]。

## 实例方法

### clipPath

```dart
void clipPath(Path path, {bool doAntiAlias = true})
```

将裁剪区域缩小为当前裁剪与给定 [Path] 的交集。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/clip_path.png)

如果 [doAntiAlias] 为 `true`，该裁剪将启用抗锯齿。

如果多个绘制命令与裁剪边界相交，可能会导致裁剪边界处的混合结果不正确。关于如何解决此问题，参阅 [saveLayer] 中的讨论。

### clipRRect

```dart
void clipRRect(RRect rrect, {bool doAntiAlias = true})
```

将裁剪区域缩小为当前裁剪与给定圆角矩形的交集。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/clip_rrect.png)

如果 [doAntiAlias] 为 `true`，该裁剪将启用抗锯齿。

如果多个绘制命令与裁剪边界相交，可能会导致裁剪边界处的混合结果不正确。关于如何解决此问题及使用 [clipRRect] 的一些示例，参阅 [saveLayer] 中的讨论。

### clipRSuperellipse

```dart
void clipRSuperellipse(
  RSuperellipse rsuperellipse, {
  bool doAntiAlias = true,
})
```

将裁剪区域缩小为当前裁剪与给定圆角超椭圆的交集。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/clip_rsuperellipse.png)

如果 [doAntiAlias] 为 `true`，该裁剪将启用抗锯齿。

如果多个绘制命令与裁剪边界相交，可能会导致裁剪边界处的混合结果不正确。关于如何解决此问题及使用 [clipRSuperellipse] 的一些示例，参阅 [saveLayer] 中的讨论。

### clipRect

```dart
void clipRect(
  Rect rect, {
  ClipOp clipOp = ClipOp.intersect,
  bool doAntiAlias = true,
})
```

将裁剪区域缩小为当前裁剪与给定矩形的交集。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/clip_rect.png)

如果 [doAntiAlias] 为 `true`，该裁剪将启用抗锯齿。

如果多个绘制命令与裁剪边界相交，可能会导致裁剪边界处的混合结果不正确。关于如何解决此问题，参阅 [saveLayer] 中的讨论。

使用 [ClipOp.difference] 可从当前裁剪中减去给定矩形。

### drawArc

```dart
void drawArc(
  Rect rect,
  double startAngle,
  double sweepAngle,
  bool useCenter,
  Paint paint,
)
```

绘制一段缩放以适配给定矩形的圆弧。

该圆弧从椭圆上 `startAngle` 弧度处延伸到 `startAngle` + `sweepAngle` 弧度处；0 弧度是椭圆右侧与经过矩形中心的水平线相交的点，正角度沿椭圆顺时针方向增加。如果 `useCenter` 为 `true`，该圆弧会闭合回圆心，形成一个扇形；否则该圆弧不闭合，形成一段弓形。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_draw_arc.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_draw_arc_dark.png#gh-dark-mode-only)

此方法针对绘制圆弧做了优化，应该比 [Path.arcTo] 更快。

### drawAtlas

```dart
void drawAtlas(
  Image atlas,
  List<RSTransform> transforms,
  List<Rect> rects,
  List<Color>? colors,
  BlendMode? blendMode,
  Rect? cullRect,
  Paint paint,
)
```

将一张图像——即 [atlas]（图集）——的多个部分绘制到画布上。

当需要将一张图像的许多部分绘制到画布上时（例如使用精灵图或进行缩放），此方法可以带来优化。相比多次调用 [drawImageRect]，它效率更高，还提供了更多功能，可以为每个图像部分单独应用不同的旋转或缩放，并用纯色对这些部分进行混合或调制。

此方法接收一个 [Rect] 对象列表，其中每个 [Rect] 都定义了要独立绘制的 [atlas] 图像的一部分。每个 [Rect] 都关联着 [transforms] 列表中的一个 [RSTransform] 条目，用于定义绘制该图像部分时的位置、旋转和（统一的）缩放。每个 [Rect] 还可以关联一个可选的 [Color]，在将结果混合到画布之前，会先用 [blendMode] 把该颜色与关联的图像部分组合起来。整个操作可以拆解为：

- 使用 [blendMode] 参数，将 [rects] 参数中每个条目指定的矩形图像部分，与 [colors] 列表中对应的条目混合（如果指定了颜色）。在这一步中，图像部分被视为该操作的源，关联的颜色被视为目标。
- 使用 [Paint] 对象的属性，按 [transforms] 列表中对应条目所表达的平移、旋转和缩放属性，将第一步的结果混合到画布上。

如果需要第一阶段将每个图像部分与颜色混合的操作，则 [colors] 和 [blendMode] 参数都不能为空，且 [colors] 列表中每个图像部分都必须有对应的条目。如果不需要该阶段，[colors] 参数可以为空或为空列表，[blendMode] 参数也可以为空。

可选的 [cullRect] 参数可以提供整个图集所有组件渲染坐标范围的估计值，用于与裁剪区域比较，以便在不相交时快速跳过该操作。

以下是一个用法示例，从单个精灵图集渲染多个精灵，不做任何旋转或缩放：

```dart
class Sprite {
  Sprite(this.index, this.center);
  int index;
  Offset center;
}

class MyPainter extends CustomPainter {
  MyPainter(this.spriteAtlas, this.allSprites);

  // assume spriteAtlas contains N 10x10 sprites side by side in a (N*10)x10 image
  ui.Image spriteAtlas;
  List<Sprite> allSprites;

  @override
  void paint(Canvas canvas, Size size) {
    Paint paint = Paint();
    canvas.drawAtlas(spriteAtlas, <RSTransform>[
      for (final Sprite sprite in allSprites)
        RSTransform.fromComponents(
          rotation: 0.0,
          scale: 1.0,
          // Center of the sprite relative to its rect
          anchorX: 5.0,
          anchorY: 5.0,
          // Location at which to draw the center of the sprite
          translateX: sprite.center.dx,
          translateY: sprite.center.dy,
        ),
    ], <Rect>[
      for (final Sprite sprite in allSprites)
        Rect.fromLTWH(sprite.index * 10.0, 0.0, 10.0, 10.0),
    ], null, null, null, paint);
  }

  // ...
}
```

以下是另一个用法示例，渲染带可选不透明度和旋转的精灵：

```dart
class Sprite {
  Sprite(this.index, this.center, this.alpha, this.rotation);
  int index;
  Offset center;
  int alpha;
  double rotation;
}

class MyPainter extends CustomPainter {
  MyPainter(this.spriteAtlas, this.allSprites);

  // assume spriteAtlas contains N 10x10 sprites side by side in a (N*10)x10 image
  ui.Image spriteAtlas;
  List<Sprite> allSprites;

  @override
  void paint(Canvas canvas, Size size) {
    Paint paint = Paint();
    canvas.drawAtlas(spriteAtlas, <RSTransform>[
      for (final Sprite sprite in allSprites)
        RSTransform.fromComponents(
          rotation: sprite.rotation,
          scale: 1.0,
          // Center of the sprite relative to its rect
          anchorX: 5.0,
          anchorY: 5.0,
          // Location at which to draw the center of the sprite
          translateX: sprite.center.dx,
          translateY: sprite.center.dy,
        ),
    ], <Rect>[
      for (final Sprite sprite in allSprites)
        Rect.fromLTWH(sprite.index * 10.0, 0.0, 10.0, 10.0),
    ], <Color>[
      for (final Sprite sprite in allSprites)
        Colors.white.withAlpha(sprite.alpha),
    ], BlendMode.srcIn, null, paint);
  }

  // ...
}
```

[transforms] 和 [rects] 两个列表的长度必须相等；如果 [colors] 参数非空，它必须为空或与前两个列表长度相同。

另请参阅：

- [drawRawAtlas]，以类型化数据列表（而非对象）形式接收参数。

### drawCircle

```dart
void drawCircle(Offset c, double radius, Paint paint)
```

以第一个参数给出的点为圆心，绘制一个半径为第二个参数所给出值的圆，使用第三个参数给出的 [Paint]。该圆是填充、描边还是两者都做，由 [Paint.style] 控制。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_circle.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_circle_dark.png#gh-dark-mode-only)

### drawColor

```dart
void drawColor(Color color, BlendMode blendMode)
```

将给定的 [Color] 应用给定的 [BlendMode] 绘制到画布上，以给定颜色为源、背景为目标。

### drawDRRect

```dart
void drawDRRect(RRect outer, RRect inner, Paint paint)
```

使用给定的 [Paint] 绘制一个由两个圆角矩形之差构成的形状。该形状是填充、描边还是两者都做，由 [Paint.style] 控制。

此形状几乎——但又不完全——像一个圆环。

### drawImage

```dart
void drawImage(Image image, Offset offset, Paint paint)
```

将给定的 [Image] 绘制到画布上，其左上角位于给定的 [Offset] 处。该图像使用给定的 [Paint] 合成到画布中。

### drawImageNine

```dart
void drawImageNine(Image image, Rect center, Rect dst, Paint paint)
```

使用给定的 [Paint] 将给定的 [Image] 绘制到画布上。

该图像通过绘制两条水平线和两条垂直线被拆分为九个部分，`center` 参数描述了这四条线彼此相交形成的四个点所构成的矩形。（这样会形成一个 3x3 的区域网格，中心区域由 `center` 参数描述。）

四个角上的区域会不经缩放地绘制到 `dst` 描述的目标矩形的四个角上。其余五个区域会被拉伸，以在保持相对位置的同时精确覆盖目标矩形。

### drawImageRect

```dart
void drawImageRect(Image image, Rect src, Rect dst, Paint paint)
```

将给定图像中 `src` 参数所描述的子区域，绘制到画布上由 `dst` 参数给出的坐标轴对齐矩形中。

这可能会从 `src` 矩形之外采样，最多超出所应用滤镜宽度的一半。

对同一张图像使用不同参数多次调用此方法时，可以合并为对 [drawAtlas] 的单次调用，以提升性能。

### drawLine

```dart
void drawLine(Offset p1, Offset p2, Paint paint)
```

使用给定的画笔在给定的两点之间绘制一条线。此线条会被描边，此次调用会忽略 [Paint.style] 的值。

`p1` 和 `p2` 参数会被解读为相对于原点的偏移量。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_line.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_line_dark.png#gh-dark-mode-only)

### drawOval

```dart
void drawOval(Rect rect, Paint paint)
```

使用给定的 [Paint] 绘制一个填满给定坐标轴对齐矩形的坐标轴对齐椭圆。该椭圆是填充、描边还是两者都做，由 [Paint.style] 控制。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_oval.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_oval_dark.png#gh-dark-mode-only)

### drawPaint

```dart
void drawPaint(Paint paint)
```

用给定的 [Paint] 填满整个画布。

要用纯色和混合模式填满画布，可考虑改用 [drawColor]。

### drawParagraph

```dart
void drawParagraph(Paragraph paragraph, Offset offset)
```

将给定 [Paragraph] 中的文本绘制到此画布上给定的 [Offset] 处。

该 [Paragraph] 对象必须已先调用过 [Paragraph.layout]。

要对齐文本，需在传给 [ParagraphBuilder.new] 构造函数的 [ParagraphStyle] 对象上设置 `textAlign`。更多详情参阅 [TextAlign] 以及 [ParagraphStyle.new] 处的讨论。

如果文本左对齐或两端对齐，左边距会位于 `offset` 参数的 [Offset.dx] 坐标所指定的位置。

如果文本右对齐或两端对齐，右边距会位于 `offset` 参数的 [Offset.dx] 坐标加上传给 [Paragraph.layout] 的 [ParagraphConstraints.width] 所描述的位置。

如果文本居中，居中轴会位于 `offset` 参数的 [Offset.dx] 坐标加上传给 [Paragraph.layout] 的 [ParagraphConstraints.width] 的一半所描述的位置。

### drawPath

```dart
void drawPath(Path path, Paint paint)
```

使用给定的 [Paint] 绘制给定的 [Path]。

该形状是填充、描边还是两者都做，由 [Paint.style] 控制。如果该路径被填充，其中的子路径会被隐式闭合（参阅 [Path.close]）。

绘制简单形状（如矩形、椭圆或圆角矩形）时，应优先使用 [drawRect]、[drawOval] 或 [drawRRect] 等方法，而非 [drawPath]。绘制简单形状的方法通常比绘制一个 [Path] 更高效。

### drawPicture

```dart
void drawPicture(Picture picture)
```

将给定的 picture 绘制到画布上。要创建一个 picture，参阅 [PictureRecorder]。

### drawPoints

```dart
void drawPoints(
  PointMode pointMode,
  List<Offset> points,
  Paint paint,
)
```

按照给定的 [PointMode] 绘制一系列点。

`points` 参数会被解读为相对于原点的偏移量。

`paint` 用于绘制每个点（[PointMode.points]）或线条（[PointMode.lines] 或 [PointMode.polygon]），会忽略 [Paint.style]。

另请参阅：

- [drawRawPoints]，以 [Float32List]（而非 `List<Offset>`）形式接收 `points`。

### drawRRect

```dart
void drawRRect(RRect rrect, Paint paint)
```

使用给定的 [Paint] 绘制一个圆角矩形。该矩形是填充、描边还是两者都做，由 [Paint.style] 控制。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_rrect.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_rrect_dark.png#gh-dark-mode-only)

### drawRSuperellipse

```dart
void drawRSuperellipse(RSuperellipse rsuperellipse, Paint paint)
```

使用给定的 [Paint] 绘制一个圆角超椭圆。该形状会被填充，此次调用会忽略 [Paint.style] 的值。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_rsuperellipse.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_rsuperellipse.png#gh-dark-mode-only)

### drawRawAtlas

```dart
void drawRawAtlas(
  Image atlas,
  Float32List rstTransforms,
  Float32List rects,
  Int32List? colors,
  BlendMode? blendMode,
  Rect? cullRect,
  Paint paint,
)
```

将一张图像——即 [atlas]（图集）——的多个部分绘制到画布上。

当需要将一张图像的许多部分绘制到画布上时（例如使用精灵图或进行缩放），此方法可以带来优化。相比多次调用 [drawImageRect]，它效率更高，还提供了更多功能，可以为每个图像部分单独应用不同的旋转或缩放，并用纯色对这些部分进行混合或调制。由于参数中的数据已经打包为渲染代码可直接使用的格式，此方法也比 [drawAtlas] 更高效。

关于此方法如何使用其参数在画布上绘制的完整说明，参阅 [drawAtlas] 方法的描述。

[rstTransforms] 参数会被解读为一组四元组的列表，每个四元组为 ([RSTransform.scos]、[RSTransform.ssin]、[RSTransform.tx]、[RSTransform.ty])。

[rects] 参数会被解读为一组四元组的列表，每个四元组为 ([Rect.left]、[Rect.top]、[Rect.right]、[Rect.bottom])。

[colors] 参数可以为空，会被解读为一组 32 位颜色的列表，打包方式与 [Color.value] 相同。如果 [colors] 参数非空，则 [blendMode] 参数也不能为空。

以下是一个用法示例，从单个精灵图集渲染多个精灵，不做任何旋转或缩放：

```dart
class Sprite {
  Sprite(this.index, this.center);
  int index;
  Offset center;
}

class MyPainter extends CustomPainter {
  MyPainter(this.spriteAtlas, this.allSprites);

  // assume spriteAtlas contains N 10x10 sprites side by side in a (N*10)x10 image
  ui.Image spriteAtlas;
  List<Sprite> allSprites;

  @override
  void paint(Canvas canvas, Size size) {
    // For best advantage, these lists should be cached and only specific
    // entries updated when the sprite information changes. This code is
    // illustrative of how to set up the data and not a recommendation for
    // optimal usage.
    Float32List rectList = Float32List(allSprites.length * 4);
    Float32List transformList = Float32List(allSprites.length * 4);
    for (int i = 0; i < allSprites.length; i++) {
      Sprite sprite = allSprites[i];
      final double rectX = sprite.index * 10.0;
      rectList[i * 4 + 0] = rectX;
      rectList[i * 4 + 1] = 0.0;
      rectList[i * 4 + 2] = rectX + 10.0;
      rectList[i * 4 + 3] = 10.0;

      // This example sets the RSTransform values directly for a common case of no
      // rotations or scales and just a translation to position the atlas entry. For
      // more complicated transforms one could use the RSTransform class to compute
      // the necessary values or do the same math directly.
      transformList[i * 4 + 0] = 1.0;
      transformList[i * 4 + 1] = 0.0;
      transformList[i * 4 + 2] = sprite.center.dx - 5.0;
      transformList[i * 4 + 3] = sprite.center.dy - 5.0;
    }
    Paint paint = Paint();
    canvas.drawRawAtlas(spriteAtlas, transformList, rectList, null, null, null, paint);
  }

  // ...
}
```

以下是另一个用法示例，渲染带可选不透明度和旋转的精灵：

```dart
class Sprite {
  Sprite(this.index, this.center, this.alpha, this.rotation);
  int index;
  Offset center;
  int alpha;
  double rotation;
}

class MyPainter extends CustomPainter {
  MyPainter(this.spriteAtlas, this.allSprites);

  // assume spriteAtlas contains N 10x10 sprites side by side in a (N*10)x10 image
  ui.Image spriteAtlas;
  List<Sprite> allSprites;

  @override
  void paint(Canvas canvas, Size size) {
    // For best advantage, these lists should be cached and only specific
    // entries updated when the sprite information changes. This code is
    // illustrative of how to set up the data and not a recommendation for
    // optimal usage.
    Float32List rectList = Float32List(allSprites.length * 4);
    Float32List transformList = Float32List(allSprites.length * 4);
    Int32List colorList = Int32List(allSprites.length);
    for (int i = 0; i < allSprites.length; i++) {
      Sprite sprite = allSprites[i];
      final double rectX = sprite.index * 10.0;
      rectList[i * 4 + 0] = rectX;
      rectList[i * 4 + 1] = 0.0;
      rectList[i * 4 + 2] = rectX + 10.0;
      rectList[i * 4 + 3] = 10.0;

      // 由于精灵包含不易直接处理的旋转值，此示例使用一个 RSTransform
      // 对象，通过工厂辅助方法计算变换所需的各个值。但如果这些值的数学
      // 计算可以从精灵的其他计算中直接推导出来，也可以在精灵更新代码
      // 中直接生成这些值。
      final RSTransform transform = RSTransform.fromComponents(
        rotation: sprite.rotation,
        scale: 1.0,
        // Center of the sprite relative to its rect
        anchorX: 5.0,
        anchorY: 5.0,
        // Location at which to draw the center of the sprite
        translateX: sprite.center.dx,
        translateY: sprite.center.dy,
      );
      transformList[i * 4 + 0] = transform.scos;
      transformList[i * 4 + 1] = transform.ssin;
      transformList[i * 4 + 2] = transform.tx;
      transformList[i * 4 + 3] = transform.ty;

      // 此示例直接计算颜色值，但也可以计算出一个真正的 Color 对象，
      // 并使用其 Color.value 获取器得到同样的结果。由于这里使用的是
      // BlendMode.srcIn，这些颜色只有 alpha 分量有意义，因此这里
      // 只是一个简单的位移操作。
      colorList[i] = sprite.alpha << 24;
    }
    Paint paint = Paint();
    canvas.drawRawAtlas(spriteAtlas, transformList, rectList, colorList, BlendMode.srcIn, null, paint);
  }

  // ...
}
```

另请参阅：

- [drawAtlas]，以对象（而非类型化数据列表）形式接收参数。

### drawRawPoints

```dart
void drawRawPoints(
  PointMode pointMode,
  Float32List points,
  Paint paint,
)
```

按照给定的 [PointMode] 绘制一系列点。

`points` 参数会被解读为一组浮点数对的列表，每一对分别表示相对于原点的 x、y 偏移量。

`paint` 用于绘制每个点（[PointMode.points]）或线条（[PointMode.lines] 或 [PointMode.polygon]），会忽略 [Paint.style]。

另请参阅：

- [drawPoints]，以 `List<Offset>`（而非 `List<Float32List>`）形式接收 `points`。

### drawRect

```dart
void drawRect(Rect rect, Paint paint)
```

使用给定的 [Paint] 绘制一个矩形。该矩形是填充、描边还是两者都做，由 [Paint.style] 控制。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_rect.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/canvas_rect_dark.png#gh-dark-mode-only)

### drawShadow

```dart
void drawShadow(
  Path path,
  Color color,
  double elevation,
  bool transparentOccluder,
)
```

为一个 [Path] 绘制阴影，表示给定的 material 高度（elevation）。

如果遮挡对象不透明，`transparentOccluder` 参数应为 `false`；如果遮挡对象不是不透明的，则应为 `true`。

参数不能为空。

### drawVertices

```dart
void drawVertices(
  Vertices vertices,
  BlendMode blendMode,
  Paint paint,
)
```

将一组 [Vertices] 作为一个或多个三角形绘制到画布上。

[Paint.color] 属性指定用于这些三角形的默认颜色。

如果设置了 [Paint.shader] 属性，会完全覆盖该颜色，改用指定的 [ImageShader]、[Gradient] 或其他着色器给出的颜色。

`blendMode` 参数用于控制 `vertices` 中的颜色与 `paint` 中的颜色如何组合。如果 `vertices` 中没有指定颜色，`blendMode` 不产生任何效果。如果 `vertices` 中有颜色，则会使用 `blendMode` 参数，将 `paint` 中 [Paint.shader] 或 [Paint.color] 给出的颜色与 `vertices` 中指定的颜色混合。在此混合过程中，`paint` 参数给出的颜色被视为源，`vertices` 给出的颜色被视为目标。[BlendMode.dst] 会忽略 `paint`，只使用 `vertices` 的颜色；[BlendMode.src] 会忽略 `vertices` 的颜色，只使用 `paint` 中的颜色。

所有参数都不能为空。

另请参阅：

- [Vertices.new]，创建一组用于在画布上绘制的顶点。
- [Vertices.raw]，使用类型化数据列表（而非未编码的列表）创建顶点。
- [paint]，图像着色器可用于在三角网格上绘制图像。

### getDestinationClipBounds

```dart
Rect getDestinationClipBounds()
```

返回此 [Canvas] 对象当前保存栈内所有已执行裁剪方法组合结果的保守边界，以 [Picture] 将被渲染到的目标坐标空间来度量。

与 [getLocalClipBounds] 不同，此边界不会向外舍入到整数像素边界，因为如果正在构建的 [Picture] 在渲染或添加到场景时还会进一步变换，目标坐标空间可能并不代表像素。要确定真正受影响的像素，应先应用这些外部变换，再将结果向外舍入到整数像素边界。最常见的情况是，[Picture] 对象会在场景中以代表设备像素比（Device Pixel Ratio）的缩放变换来渲染。

{@macro dart.ui.canvas.conservativeClipBounds}

### getLocalClipBounds

```dart
Rect getLocalClipBounds()
```

返回此 [Canvas] 对象当前保存栈内所有已执行裁剪方法组合结果的保守边界，以当前执行渲染操作所处的局部坐标空间来度量。

组合后的裁剪结果会先向外舍入到整数像素边界，再变换回局部坐标空间，这样可以顾及渲染操作（尤其是抗锯齿时）中的像素舍入误差。由于 [Picture] 最终可能会在变换中的组件或图层的上下文中渲染到场景中，此结果可能因为过早舍入而显得过于保守。结合外部变换、在真实设备坐标系中进行舍入，使用 [getDestinationClipBounds] 方法能得到更精确的结果，但此值可能提供一种更便捷的近似方式，用于将渲染操作与已确立的裁剪进行比较。

{@template dart.ui.canvas.conservativeClipBounds}
此边界的保守估计，是基于对所有以 [ClipOp.intersect] 执行的裁剪方法的边界取交集，并可能忽略任何以 [ClipOp.difference] 执行的裁剪方法。[ClipOp] 参数只存在于 [clipRect] 方法中。

要理解此边界估计为何可能是保守的，可以考虑以下两次裁剪方法调用：

```dart
void draw(Canvas canvas) {
  canvas.clipPath(Path()
    ..addRect(const Rect.fromLTRB(10, 10, 20, 20))
    ..addRect(const Rect.fromLTRB(80, 80, 100, 100)));
  canvas.clipPath(Path()
    ..addRect(const Rect.fromLTRB(80, 10, 100, 20))
    ..addRect(const Rect.fromLTRB(10, 80, 20, 100)));
  // ...
}
```

执行完这两次调用后，由于两条路径没有重叠区域，实际上已经没有可绘制的区域了。但在这种情况下，[getLocalClipBounds] 会返回一个从 `10, 10` 到 `100, 100` 的矩形，因为它在计算保守估计时只对两个路径对象的边界取交集。

裁剪边界不受任何外层 [saveLayer] 调用边界的影响，因为引擎目前并不保证在渲染期间严格遵循这些边界。

能够改变当前裁剪的方法包括 [clipRect]、[clipRRect] 和 [clipPath]。[restore] 方法也可以将当前裁剪恢复为其关联的 [save] 或 [saveLayer] 调用之前的值，从而改变当前裁剪。
{@endtemplate}

### getSaveCount

```dart
int getSaveCount()
```

返回保存栈中的条目数，包含初始状态在内。也就是说，对于一个全新的画布返回 1；每次调用 [save] 和 [saveLayer] 都会使其递增，每次与之匹配的 [restore] 调用都会使其递减。

此数值不会低于 1。

### getTransform

```dart
Float64List getTransform()
```

返回当前变换，它是自此 [Canvas] 对象创建以来所有已执行变换方法的组合结果，并遵循保存/恢复的历史记录。

能够改变当前变换的方法包括 [translate]、[scale]、[rotate]、[skew] 和 [transform]。[restore] 方法也可以将当前变换恢复为其关联的 [save] 或 [saveLayer] 调用之前的值，从而改变当前变换。

### restore

```dart
void restore()
```

弹出当前保存栈中的一项（如果有的话），否则不做任何操作。

使用 [save] 和 [saveLayer] 将状态压入栈中。

如果该状态是通过 [saveLayer] 压入的，此调用还会使新图层合成到前一个图层中。

### restoreToCount

```dart
void restoreToCount(int count)
```

将保存栈恢复到此前的某个层级，该层级值可以从 [getSaveCount] 获得。如果 [count] 小于 1，栈会恢复到其初始状态。如果 [count] 大于当前的 [getSaveCount]，则不做任何操作。

使用 [save] 和 [saveLayer] 将状态压入栈中。

如果此调用恢复的任意状态栈层级是通过 [saveLayer] 压入的，此调用还会使那些图层合成到它们各自的前一个图层中。

### rotate

```dart
void rotate(double radians)
```

为当前变换添加一个旋转。参数以弧度表示，沿顺时针方向。

### save

```dart
void save()
```

将当前变换和裁剪的一份副本保存到保存栈中。

调用 [restore] 可弹出保存栈。

另请参阅：

- [saveLayer]，效果相同，但额外还会将直到匹配的 [restore] 之间执行的命令分组。

### saveLayer

```dart
void saveLayer(Rect? bounds, Paint paint)
```

将当前变换和裁剪的一份副本保存到保存栈中，然后创建一个新的分组，之后的调用都会成为该分组的一部分。当保存栈稍后被弹出时，该分组会被压平为一个图层，并应用给定 `paint` 的 [Paint.colorFilter] 和 [Paint.blendMode]。

这样就可以创建复合效果，例如让一组绘制命令整体呈现半透明。如果不使用 [saveLayer]，该组中的每个部分都会单独绘制，因此重叠的地方会比不重叠的地方更暗。通过使用 [saveLayer] 将它们分组，可以先用不透明的颜色绘制它们，再使用 [saveLayer] 的画笔让整个组变为半透明。

调用 [restore] 可弹出保存栈，并将画笔应用到该分组上。

## 将 saveLayer 与裁剪配合使用

当一个矩形裁剪操作（来自 [clipRect]）与光栅缓冲区不是坐标轴对齐的，或者当该裁剪操作不是直边的（例如由 [clipRRect] 创建的圆角矩形裁剪，或由 [clipPath] 创建的任意复杂路径裁剪），裁剪的边缘就需要做抗锯齿处理。

如果两次绘制调用在这样一个裁剪区域的边缘重叠，且不使用 [saveLayer]，第一次绘制会先与背景做抗锯齿处理，然后第二次绘制会与第一次绘制和背景混合后的结果做抗锯齿处理。另一方面，如果在建立裁剪后立即使用 [saveLayer]，第二次绘制会在该图层中覆盖第一次绘制，因此当该图层被裁剪并合成时（即调用 [restore] 时），只有第二次绘制会单独与背景做抗锯齿处理。

例如，下面这个 [CustomPainter.paint] 方法绘制出一个干净的白色圆角矩形：

```dart
void paint(Canvas canvas, Size size) {
  Rect rect = Offset.zero & size;
  canvas.save();
  canvas.clipRRect(RRect.fromRectXY(rect, 100.0, 100.0));
  canvas.saveLayer(rect, Paint());
  canvas.drawPaint(Paint()..color = Colors.red);
  canvas.drawPaint(Paint()..color = Colors.white);
  canvas.restore();
  canvas.restore();
}
```

而下面这个方法则会渲染出一圈红色轮廓——因为红色画笔在裁剪边缘与背景做了抗锯齿处理，随后白色画笔同样与背景（_包括已裁剪的红色画笔_）做了抗锯齿处理：

```dart
void paint(Canvas canvas, Size size) {
  // (this example renders poorly, prefer the example above)
  Rect rect = Offset.zero & size;
  canvas.save();
  canvas.clipRRect(RRect.fromRectXY(rect, 100.0, 100.0));
  canvas.drawPaint(Paint()..color = Colors.red);
  canvas.drawPaint(Paint()..color = Colors.white);
  canvas.restore();
}
```

如果裁剪只影响一次绘制操作，这个问题就不存在了。例如，下面的 paint 方法绘制出一对干净的白色圆角矩形，即使这些裁剪并未在单独的图层上完成：

```dart
void paint(Canvas canvas, Size size) {
  canvas.save();
  canvas.clipRRect(RRect.fromRectXY(Offset.zero & (size / 2.0), 50.0, 50.0));
  canvas.drawPaint(Paint()..color = Colors.white);
  canvas.restore();
  canvas.save();
  canvas.clipRRect(RRect.fromRectXY(size.center(Offset.zero) & (size / 2.0), 50.0, 50.0));
  canvas.drawPaint(Paint()..color = Colors.white);
  canvas.restore();
}
```

（顺带一提，与其像这样使用 [clipRRect] 和 [drawPaint] 来绘制圆角矩形，不如优先使用 [drawRRect] 方法。这些示例中使用 [drawPaint] 只是作为"会被裁剪的复杂绘制操作"的代表，用来说明这一点。）

## 性能考量

总的来说，[saveLayer] 的开销相对较高。

GPU（图形处理单元，即处理图形的硬件）有多种不同的硬件架构，但大多数都会为了性能而对命令进行批处理和重新排序。使用图层时，会导致渲染管线不得不切换渲染目标（从一个图层切换到另一个图层）。渲染目标切换可能会刷新 GPU 的命令缓冲区，这通常意味着更大批处理所能带来的优化会因此失效。渲染目标切换还会产生大量内存搬迁，因为 GPU 需要把当前帧缓冲区的内容从针对写入优化的内存区域拷贝出来，等之前的渲染目标（图层）恢复时再拷贝回去。

另请参阅：

- [save]，保存当前状态，但不会为后续命令创建新图层。
- [BlendMode]，讨论了 [Paint.blendMode] 与 [saveLayer] 的配合使用。

### scale

```dart
void scale(double sx, [double? sy])
```

为当前变换添加一个坐标轴对齐的缩放，第一个参数控制水平方向的缩放，第二个参数控制垂直方向的缩放。

如果未指定 [sy]，两个方向都会使用 [sx] 作为缩放系数。

### skew

```dart
void skew(double sx, double sy)
```

为当前变换添加一个坐标轴对齐的错切，第一个参数是围绕原点顺时针方向的水平错切量（以"升高/前进"的单位表示），第二个参数是围绕原点顺时针方向的垂直错切量（同样以"升高/前进"的单位表示）。

### transform

```dart
void transform(Float64List matrix4)
```

将当前变换与指定的 4x4 变换矩阵相乘，该矩阵以列主序的数值列表形式给出。

### translate

```dart
void translate(double dx, double dy)
```

为当前变换添加一个平移，第一个参数使坐标空间沿水平方向平移，第二个参数使其沿垂直方向平移。
