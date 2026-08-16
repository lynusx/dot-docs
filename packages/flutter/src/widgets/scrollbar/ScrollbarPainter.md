---
title: ScrollbarPainter
slug: ScrollbarPainter-class
---

绘制滚动条的轨道和滑块。

滚动条沿其滚动方向的尺寸通常与屏幕上完全可见内容的百分比成正比，只要该尺寸不小于 [minLength] 且未处于过度滚动状态。

如果 [padding] 是 [EdgeInsetsDirectional]，则必须提供非空的 [textDirection] 才能正确解析内边距的值。

与继承自 [CustomPainter] 且只在 [shouldRepaint] 返回 true 时才重绘（这需要重新构建这个 [CustomPainter]）的普通画笔不同，这个画笔有额外的优化：在以下情况下只重绘而不重建：

- 滚动位置发生变化时；以及
- 滚动条淡出时。

用新的 [ScrollMetrics] 调用 [update] 会重绘新的滚动条位置。

更新提供的 [fadeoutOpacityAnimation] 的值会以新的不透明度重绘。

不再使用这个 [ScrollbarPainter] 时，必须对它调用 [dispose]。

另请参阅：

- [Scrollbar]，用于在 Material Design 风格下为 [Scrollable] 显示滚动条的组件。
- [CupertinoScrollbar]，用于在 iOS 风格下为 [Scrollable] 显示滚动条的组件。

## 构造函数

### new

```dart
ScrollbarPainter({
  required Color color,
  required Animation<double> fadeoutOpacityAnimation,
  Color trackColor = const Color(0x00000000),
  Color trackBorderColor = const Color(0x00000000),
  TextDirection? textDirection,
  double thickness = _kScrollbarThickness,
  EdgeInsetsGeometry padding = EdgeInsets.zero,
  double mainAxisMargin = 0.0,
  double crossAxisMargin = 0.0,
  Radius? radius,
  Radius? trackRadius,
  OutlinedBorder? shape,
  double minLength = _kMinThumbExtent,
  double? minOverscrollLength,
  ScrollbarOrientation? scrollbarOrientation,
  bool ignorePointer = false,
})
```

创建一个由构造参数指定各项自定义配置的滚动条。

## 实例属性

### color

无 setter
滑块的 [Color]。不能为 null。

### crossAxisMargin

无 setter
从滚动条滑块到最近的交叉轴边缘的距离，单位为逻辑像素。

滚动条轨道会占用这部分空间。

默认为零。

### fadeoutOpacityAnimation

决定滑块不透明度的不透明度 [Animation]。这个 [Listenable] 的值发生变化时会自动触发重绘。不能为 null。

### ignorePointer

无 setter
该画笔在命中测试期间是否会被忽略。

### mainAxisMargin

无 setter
从滚动条滑块的起点和终点到视口边缘的距离，单位为逻辑像素。它会影响可用绘制区域的大小。

滚动条轨道会占用这部分空间。

不能为 null，默认值为 0。

### minLength

无 setter
当可滚动总范围很大、当前可见视口很小，且视口未发生过度滚动时，滚动条滑块可以收缩到的最小首选尺寸。

为了适配可用绘制区域，滚动条的尺寸可能会缩小到比 [minLength] 更小。例如，当 [minLength] 为 `double.infinity` 时，若 [ScrollMetrics.viewportDimension] 与 [mainAxisMargin] 均为有限值，该值将不会被遵循。

不能为 null，且该值必须大于等于 [minOverscrollLength]（后者又必须 >= 0）。默认值为 18.0。

### minOverscrollLength

无 setter
在视口发生过度滚动时，滚动条滑块可以收缩到的最小首选尺寸。

在过度滚动时，为了适配可用绘制区域，滚动条的尺寸可能会缩小到比 [minOverscrollLength] 更小。例如，当 [minOverscrollLength] 为 `double.infinity` 时，若 [ScrollMetrics.viewportDimension] 与 [mainAxisMargin] 均为有限值，该值将不会被遵循。

该值应小于等于 [minLength] 且大于等于 0。为 null 时，默认取 [minLength] 的值。

### padding

无 setter
用于在滚动条的起点、终点，以及其边到最近边缘之间进行内缩的间距量，单位为逻辑像素。

通常设为当前的 [MediaQueryData.padding]，以避免屏幕缺口等局部遮挡。如果只是想在滚动条周围添加额外边距，请参见 [mainAxisMargin]。

默认为 [EdgeInsets.zero]。四个方向的偏移量都必须大于等于零。

为支持 RTL（从右到左）布局，可以提供 [EdgeInsetsDirectional]，但同时必须提供非空的 [textDirection] 才能正确解析内边距的值。滚动条会根据文字方向自动调整内边距。

### radius

无 setter
如果滚动条应有圆角，则为圆角的 [Radius]。

若 [radius] 为 null，滚动条将呈矩形。

### scrollbarOrientation

无 setter
{@template flutter.widgets.Scrollbar.scrollbarOrientation}
决定滚动条的方向。

[ScrollbarOrientation.top] 将滚动条放置在屏幕顶部。[ScrollbarOrientation.bottom] 将滚动条放置在屏幕底部。[ScrollbarOrientation.left] 将滚动条放置在屏幕左侧。[ScrollbarOrientation.right] 将滚动条放置在屏幕右侧。

[ScrollbarOrientation.top] 和 [ScrollbarOrientation.bottom] 只能用于垂直滚动。[ScrollbarOrientation.left] 和 [ScrollbarOrientation.right] 只能用于水平滚动。

对于垂直滚动，方向默认在 [TextDirection.ltr] 下为 [ScrollbarOrientation.right]，在 [TextDirection.rtl] 下为 [ScrollbarOrientation.left]。对于水平滚动，方向默认为 [ScrollbarOrientation.bottom]。
{@endtemplate}

### shape

无 setter
滚动条滑块的 [OutlinedBorder]。

[radius] 和 [shape] 只能指定其中一个。如果只是想要圆角矩形，直接指定 [radius] 最简单。默认情况下，滚动条滑块的形状是一个简单的矩形。

如果指定了 [shape]，滑块将采用传入的 [OutlinedBorder] 的形状，并用 [color]（未指定时为灰色）填充。

### textDirection

无 setter
[BuildContext] 的 [TextDirection]，决定滚动条出现在屏幕的哪一侧（即末端一侧）。必须在调用 paint 之前设置。

### thickness

无 setter
滚动条在其交叉轴方向上的厚度，单位为逻辑像素。不能为 null。

### trackBorderColor

无 setter
轨道边框的 [Color]。不能为 null。

### trackColor

无 setter
轨道的 [Color]。不能为 null。

### trackRadius

无 setter
Scrollbar 轨道圆角的 [Radius]。

若 [trackRadius] 为 null，Scrollbar 的轨道将呈矩形。

## 实例方法

### getThumbScrollOffset

```dart
double getThumbScrollOffset()
```

滑块在轨道中对应的滚动偏移量。

### getTrackToScroll

```dart
double getTrackToScroll(double thumbOffsetLocal)
```

在滑块轨道位置与对应的滚动位置之间进行转换。

参数 `thumbOffsetLocal` 是滑块轨道中的一个位置。

### hitTestInteractive

```dart
bool hitTestInteractive(
  Offset position,
  PointerDeviceKind kind, {
  bool forHover = false,
})
```

与 hitTest 相同，但在 [PointerEvent] 由 [PointerDeviceKind.touch] 触发时会包含一些内边距，以确保该区域不会小到用户难以交互。

使用 [PointerDeviceKind.mouse] 悬停在滚动条上时的命中测试区域同样会使用这一额外的内边距。这是为了更方便与滚动条交互，使其能基于接近程度就响应鼠标。当 `forHover` 为 true 时，将使用这一更大的命中测试区域。

### hitTestOnlyThumbInteractive

```dart
bool hitTestOnlyThumbInteractive(
  Offset position,
  PointerDeviceKind kind,
)
```

与 hitTestInteractive 相同，但排除了滚动条的轨道部分。用于仅判断与滚动条滑块的交互。

### update

```dart
void update(ScrollMetrics metrics, AxisDirection axisDirection)
```

使用新的 [ScrollMetrics] 更新。如果度量值发生变化，滚动条会根据这些新的度量值显示并重绘自身。

滚动条会保持显示在屏幕上。

### updateThickness

```dart
void updateThickness(double nextThickness, Radius nextRadius)
```

使用新的滚动条厚度和圆角更新并重绘。
