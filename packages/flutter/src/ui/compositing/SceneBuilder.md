---
title: SceneBuilder
slug: SceneBuilder-class
---

构建一个包含给定视觉内容的 [Scene]。

构建出的 [Scene] 可以使用 [FlutterView.render] 进行渲染。

要将图形操作绘制到 [Scene] 上，需先使用 [PictureRecorder] 和 [Canvas] 创建一个 [Picture]，再通过 [addPicture] 将其添加到场景中。

## 与 Flutter 框架配合使用

Flutter 框架的 [RendererBinding] 提供了一个创建 [SceneBuilder] 对象的钩子（[RendererBinding.createSceneBuilder]），使测试能够介入场景创建逻辑。在 Flutter 框架的上下文中创建 [SceneBuilder] 时，应考虑调用 [RendererBinding.createSceneBuilder]，而不是直接调用 [SceneBuilder.new] 构造函数。

直接使用 `dart:ui` API、不经过 Flutter 框架绑定或 `flutter_test` 框架等场景，则不适用此建议。

## 实例方法

### addPerformanceOverlay

```dart
void addPerformanceOverlay(int enabledOptions, Rect bounds)
```

向场景中添加一个用于显示性能统计信息的对象。

此功能在开发期间用于评估应用的性能。`enabledOptions` 控制显示哪些统计信息，`bounds` 控制在何处显示这些统计信息。

`enabledOptions` 是一个位字段，定义了以下位：

- 0x01：displayRasterizerStatistics —— 显示光栅线程帧时间
- 0x02：visualizeRasterizerStatistics —— 以图形方式呈现光栅线程帧时间
- 0x04：displayEngineStatistics —— 显示 UI 线程帧时间
- 0x08：visualizeEngineStatistics —— 以图形方式呈现 UI 线程帧时间。将 `enabledOptions` 设为 0x0F 即可启用当前定义的全部功能。

"UI 线程"是包含主 Dart isolate（即能够调用 [FlutterView.render] 的 isolate）全部执行过程的线程。UI 线程帧时间是执行 [PlatformDispatcher.onBeginFrame] 回调所花费的总时间。"光栅线程"是（在 CPU 上运行的）线程，负责随后处理 Dart 代码提供的 [Scene]，将其转换为 GPU 命令并发送给 GPU。

更多详情另请参阅 rendering 库中的 [PerformanceOverlayOption] 枚举。

### addPicture

```dart
void addPicture(
  Offset offset,
  Picture picture, {
  bool isComplexHint = false,
  bool willChangeHint = false,
})
```

向场景中添加一个 [Picture]。

该 Picture 会在给定的 `offset` 处进行栅格化。

如果该 Picture 在后续帧中被重复使用，渲染结果*可能*会被缓存，以降低绘制该 Picture 的开销。是否缓存取决于具体后端实现。在考虑是否缓存时，会根据该 Picture 被绘制的频率及绘制开销进行启发式判断。要禁用此缓存，可将 `willChangeHint` 设为 `true`；要强制启用缓存（对于支持缓存的后端），可将 `isComplexHint` 设为 `true`。两者同时设置时，以 `willChangeHint` 为准。

一般来说，设置这些提示参数的实际作用不大。支持缓存 Picture 的后端只会对已渲染过三次的 Picture 进行缓存，因此为了避免缓存一个每帧都在变化的动画 Picture 而将 `willChangeHint` 设为 `true` 是多余的——该 Picture 本来就不会被缓存。同样，支持缓存 Picture 的后端在判断是否缓存时相对积极，因此任何复杂到值得缓存的图像，即使不将 `isComplexHint` 设为 `true`，也很可能已经被缓存了。

### addPlatformView

```dart
void addPlatformView(
  int viewId, {
  Offset offset = Offset.zero,
  double width = 0.0,
  double height = 0.0,
})
```

向场景中添加一个平台视图（例如 iOS 的 UIView）。

在 iOS 上，该图层会把当前的输出 surface 拆分为两个 surface：一个用于该平台视图之前的场景节点，另一个用于该平台视图之后的场景节点。

## 性能影响

添加额外的 surface 会使 Flutter 直接用于输出缓冲区的图形内存量翻倍。Quartz 可能会为合成 Flutter surface 与平台视图分配额外的缓冲区。

场景中存在平台视图时，Quartz 必须合成两个 Flutter surface 以及嵌入的 UIView。此外，在高于 iOS 9 的系统版本上，Flutter 帧会与 UIView 帧同步，带来额外的性能开销。

`offset` 参数在 iOS 和 Android 上不会被使用。

### addRetained

```dart
void addRetained(EngineLayer retainedLayer)
```

添加一个来自先前帧、被保留（retained）的引擎图层子树。

该保留图层子树中的所有引擎图层，都会自动追加到当前的引擎图层树中。

因此，在实现 Flutter 框架渲染层中定义的 [Layer] 概念的子类时，一旦调用了此方法，就不需要再为其子图层调用 [Layer.addToScene]。

{@macro dart.ui.sceneBuilder.oldLayerVsRetained}

### addTexture

```dart
void addTexture(
  int textureId, {
  Offset offset = Offset.zero,
  double width = 0.0,
  double height = 0.0,
  bool freeze = false,
  FilterQuality filterQuality = FilterQuality.low,
})
```

向场景中添加一个后端纹理。

该纹理会被缩放到给定的大小，并在给定的偏移处进行栅格化。

如果 `freeze` 为 `true`，则添加到场景中的纹理不会随新帧更新。`freeze` 用于调整已嵌入 Android 视图的大小时的场景：在调整 Android 视图大小时，有一段短暂时间框架无法判断最新的纹理帧使用的是旧尺寸还是新尺寸；为规避此问题，框架会在调整 Android 视图大小前先"冻结"该纹理，并在确认某一帧已采用新尺寸后再解除冻结。

### build

```dart
Scene build()
```

完成场景的构建。

返回一个 [Scene]，其中包含已添加到此场景构建器中的对象。随后可使用 [FlutterView.render] 将该 [Scene] 显示在屏幕上。

调用此函数后，该场景构建器对象即失效，无法继续使用。

### pop

```dart
void pop()
```

结束最近一次入栈操作的效果。

场景构建器内部维护一个操作栈，栈中的每个操作都会应用于添加到场景中的每个对象。调用此函数会从栈中移除最近添加的操作。

### pushBackdropFilter

```dart
BackdropFilterEngineLayer pushBackdropFilter(
  ImageFilter filter, {
  BlendMode blendMode = BlendMode.srcOver,
  BackdropFilterEngineLayer? oldLayer,
  int? backdropId,
})
```

将一个背景滤镜操作压入操作栈。

在栅格化子图层之前，给定的滤镜会应用到场景中回溯至最近一次保存图层为止的当前内容上，并使用指定的 [blendMode] 重新渲染回场景中。

如果提供了非空的 [backdropId]，该值会被视为背景的唯一标识符。在栅格化期间，第一次处理具有给定 id 的背景滤镜时，会记录并缓存背景的状态；之后所有具有相同标识符的背景滤镜都会将其滤镜应用到该缓存的背景上。正确使用 backdrop id 能够显著提升带有多个背景滤镜的应用的性能。例如，某个应用为列表视图中的每一项都使用了背景模糊滤镜，就应该让所有滤镜使用相同的 backdrop id。

如果多个重叠的背景滤镜使用相同的 backdropId，那么每个滤镜都会应用到重叠滤镜组件渲染之前的背景上。

{@macro dart.ui.sceneBuilder.oldLayer}

{@macro dart.ui.sceneBuilder.oldLayerVsRetained}

有关操作栈的详情参阅 [pop]。

### pushClipPath

```dart
ClipPathEngineLayer pushClipPath(
  Path path, {
  Clip clipBehavior = Clip.antiAlias,
  ClipPathEngineLayer? oldLayer,
})
```

将一个路径裁剪操作压入操作栈。

给定路径之外的栅格化内容会被丢弃。

{@macro dart.ui.sceneBuilder.oldLayer}

{@macro dart.ui.sceneBuilder.oldLayerVsRetained}

有关操作栈的详情参阅 [pop]。不同裁剪模式参阅 [Clip]。默认情况下，裁剪会启用抗锯齿（clip = [Clip.antiAlias]）。

### pushClipRRect

```dart
ClipRRectEngineLayer pushClipRRect(
  RRect rrect, {
  Clip clipBehavior = Clip.antiAlias,
  ClipRRectEngineLayer? oldLayer,
})
```

将一个圆角矩形裁剪操作压入操作栈。

给定圆角矩形之外的栅格化内容会被丢弃。

{@macro dart.ui.sceneBuilder.oldLayer}

{@macro dart.ui.sceneBuilder.oldLayerVsRetained}

有关操作栈的详情参阅 [pop]，不同裁剪模式参阅 [Clip]。默认情况下，裁剪会启用抗锯齿（clip = [Clip.antiAlias]）。

### pushClipRSuperellipse

```dart
ClipRSuperellipseEngineLayer pushClipRSuperellipse(
  RSuperellipse rsuperellipse, {
  Clip clipBehavior = Clip.antiAlias,
  ClipRSuperellipseEngineLayer? oldLayer,
})
```

将一个圆角超椭圆裁剪操作压入操作栈。

给定圆角超椭圆之外的栅格化内容会被丢弃。

{@macro dart.ui.sceneBuilder.oldLayer}

{@macro dart.ui.sceneBuilder.oldLayerVsRetained}

有关操作栈的详情参阅 [pop]，不同裁剪模式参阅 [Clip]。默认情况下，裁剪会启用抗锯齿（clip = [Clip.antiAlias]）。

### pushClipRect

```dart
ClipRectEngineLayer pushClipRect(
  Rect rect, {
  Clip clipBehavior = Clip.antiAlias,
  ClipRectEngineLayer? oldLayer,
})
```

将一个矩形裁剪操作压入操作栈。

给定矩形之外的栅格化内容会被丢弃。

{@macro dart.ui.sceneBuilder.oldLayer}

{@macro dart.ui.sceneBuilder.oldLayerVsRetained}

有关操作栈的详情参阅 [pop]，不同裁剪模式参阅 [Clip]。默认情况下，裁剪会启用抗锯齿（clip = [Clip.antiAlias]）。

### pushColorFilter

```dart
ColorFilterEngineLayer pushColorFilter(
  ColorFilter filter, {
  ColorFilterEngineLayer? oldLayer,
})
```

将一个颜色滤镜操作压入操作栈。

给定颜色会使用给定的混合模式应用到对象的栅格化结果上。

{@macro dart.ui.sceneBuilder.oldLayer}

{@macro dart.ui.sceneBuilder.oldLayerVsRetained}

有关操作栈的详情参阅 [pop]。

### pushImageFilter

```dart
ImageFilterEngineLayer pushImageFilter(
  ImageFilter filter, {
  Offset offset = Offset.zero,
  ImageFilterEngineLayer? oldLayer,
})
```

将一个图像滤镜操作压入操作栈。

给定滤镜会在子对象的栅格化结果合成进场景之前，先应用到这些结果上。

{@macro dart.ui.sceneBuilder.oldLayer}

{@macro dart.ui.sceneBuilder.oldLayerVsRetained}

有关操作栈的详情参阅 [pop]。

### pushOffset

```dart
OffsetEngineLayer pushOffset(
  double dx,
  double dy, {
  OffsetEngineLayer? oldLayer,
})
```

将一个偏移操作压入操作栈。

这等价于使用一个只含平移分量的矩阵调用 [pushTransform]。

{@macro dart.ui.sceneBuilder.oldLayer}

{@macro dart.ui.sceneBuilder.oldLayerVsRetained}

有关操作栈的详情参阅 [pop]。

### pushOpacity

```dart
OpacityEngineLayer pushOpacity(
  int alpha, {
  Offset? offset = Offset.zero,
  OpacityEngineLayer? oldLayer,
})
```

将一个不透明度操作压入操作栈。

给定的 alpha 值会与对象栅格化结果的 alpha 值混合。alpha 值为 0 会使对象完全不可见；alpha 值为 255 则不产生任何效果（即对象保持当前的不透明度）。

{@macro dart.ui.sceneBuilder.oldLayer}

{@macro dart.ui.sceneBuilder.oldLayerVsRetained}

有关操作栈的详情参阅 [pop]。

### pushShaderMask

```dart
ShaderMaskEngineLayer pushShaderMask(
  Shader shader,
  Rect maskRect,
  BlendMode blendMode, {
  ShaderMaskEngineLayer? oldLayer,
  FilterQuality filterQuality = FilterQuality.low,
})
```

将一个着色器遮罩操作压入操作栈。

给定的着色器会使用给定的混合模式，应用到给定矩形范围内对象的栅格化结果上。

{@macro dart.ui.sceneBuilder.oldLayer}

{@macro dart.ui.sceneBuilder.oldLayerVsRetained}

有关操作栈的详情参阅 [pop]。

### pushTransform

```dart
TransformEngineLayer pushTransform(
  Float64List matrix4, {
  TransformEngineLayer? oldLayer,
})
```

将一个变换操作压入操作栈。

对象在栅格化之前会先经过给定矩阵的变换。

{@template dart.ui.sceneBuilder.oldLayer}
如果 `oldLayer` 不为空，引擎在渲染新图层时会尝试复用为旧图层分配的资源。这纯粹是一种性能优化，不影响渲染的正确性。
{@endtemplate}

{@template dart.ui.sceneBuilder.oldLayerVsRetained}
将某个图层传给 [addRetained]，或作为 push 方法的 `oldLayer` 参数传入，都算作一次*使用*。一个图层在一个场景中最多只能被使用一次。例如，不能同时把它传给两个 push 方法，或者同时传给一个 push 方法和 `addRetained`。

当某个图层被传给 [addRetained] 时，其所有后代图层在此场景中也会被视为已使用，同样的单次使用限制也适用于这些后代图层。

当某个图层作为 `oldLayer` 参数传给 push 方法时，它在后续帧中将不能再被使用。如果希望继续复用该图层关联的资源，应保存 push 方法返回的图层对象，并在下一帧中使用该返回对象，而不是原始对象。
{@endtemplate}

有关操作栈的详情参阅 [pop]。
