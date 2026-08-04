---
title: ScrollbarPainter
slug: ScrollbarPainter-class
---

Paints a scrollbar's track and thumb.

The size of the scrollbar along its scroll direction is typically proportional to the percentage of content completely visible on screen, as long as its size isn't less than [minLength] and it isn't overscrolling.

If [padding] is an [EdgeInsetsDirectional], a non-null [textDirection] must be provided to properly resolve the padding values.

Unlike [CustomPainter]s that subclasses [CustomPainter] and only repaint when [shouldRepaint] returns true (which requires this [CustomPainter] to be rebuilt), this painter has the added optimization of repainting and not rebuilding when:

- the scroll position changes; and
- when the scrollbar fades away.

Calling [update] with the new [ScrollMetrics] will repaint the new scrollbar position.

Updating the value on the provided [fadeoutOpacityAnimation] will repaint with the new opacity.

You must call [dispose] on this [ScrollbarPainter] when it's no longer used.

See also:

- [Scrollbar] for a widget showing a scrollbar around a [Scrollable] in the Material Design style.
- [CupertinoScrollbar] for a widget showing a scrollbar around a [Scrollable] in the iOS style.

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

Creates a scrollbar with customizations given by construction arguments.

## 实例属性

### color
no setter
[Color] of the thumb. Mustn't be null.

### crossAxisMargin
no setter
Distance from the scrollbar thumb to the nearest cross axis edge in logical pixels.

The scrollbar track consumes this space.

Defaults to zero.

### fadeoutOpacityAnimation
An opacity [Animation] that dictates the opacity of the thumb. Changes in value of this [Listenable] will automatically trigger repaints. Mustn't be null.

### ignorePointer
no setter
Whether the painter will be ignored during hit testing.

### mainAxisMargin
no setter
Distance from the scrollbar thumb's start and end to the edge of the viewport in logical pixels. It affects the amount of available paint area.

The scrollbar track consumes this space.

Mustn't be null and defaults to 0.

### minLength
no setter
The preferred smallest size the scrollbar thumb can shrink to when the total scrollable extent is large, the current visible viewport is small, and the viewport is not overscrolled.

The size of the scrollbar may shrink to a smaller size than [minLength] to fit in the available paint area. E.g., when [minLength] is `double.infinity`, it will not be respected if [ScrollMetrics.viewportDimension] and [mainAxisMargin] are finite.

Mustn't be null and the value has to be greater or equal to [minOverscrollLength], which in turn is >= 0. Defaults to 18.0.

### minOverscrollLength
no setter
The preferred smallest size the scrollbar thumb can shrink to when viewport is overscrolled.

When overscrolling, the size of the scrollbar may shrink to a smaller size than [minOverscrollLength] to fit in the available paint area. E.g., when [minOverscrollLength] is `double.infinity`, it will not be respected if the [ScrollMetrics.viewportDimension] and [mainAxisMargin] are finite.

The value is less than or equal to [minLength] and greater than or equal to 0. When null, it will default to the value of [minLength].

### padding
no setter
The amount of space by which to inset the scrollbar's start and end, as well as its side to the nearest edge, in logical pixels.

This is typically set to the current [MediaQueryData.padding] to avoid partial obstructions such as display notches. If you only want additional margins around the scrollbar, see [mainAxisMargin].

Defaults to [EdgeInsets.zero]. Offsets from all four directions must be greater than or equal to zero.

For RTL (right-to-left) support, you can provide [EdgeInsetsDirectional], but you must also provide a non-null [textDirection] to properly resolve the padding values. The scrollbar will automatically adjust the padding based on the text direction.

### radius
no setter
[Radius] of corners if the scrollbar should have rounded corners.

Scrollbar will be rectangular if [radius] is null.

### scrollbarOrientation
no setter
{@template flutter.widgets.Scrollbar.scrollbarOrientation}
Dictates the orientation of the scrollbar.

[ScrollbarOrientation.top] places the scrollbar on top of the screen. [ScrollbarOrientation.bottom] places the scrollbar on the bottom of the screen. [ScrollbarOrientation.left] places the scrollbar on the left of the screen. [ScrollbarOrientation.right] places the scrollbar on the right of the screen.

[ScrollbarOrientation.top] and [ScrollbarOrientation.bottom] can only be used with a vertical scroll. [ScrollbarOrientation.left] and [ScrollbarOrientation.right] can only be used with a horizontal scroll.

For a vertical scroll the orientation defaults to [ScrollbarOrientation.right] for [TextDirection.ltr] and [ScrollbarOrientation.left] for [TextDirection.rtl]. For a horizontal scroll the orientation defaults to [ScrollbarOrientation.bottom].
{@endtemplate}

### shape
no setter
The [OutlinedBorder] of the scrollbar's thumb.

Only one of [radius] and [shape] may be specified. For a rounded rectangle, it's simplest to just specify [radius]. By default, the scrollbar thumb's shape is a simple rectangle.

If [shape] is specified, the thumb will take the shape of the passed [OutlinedBorder] and fill itself with [color] (or grey if it is unspecified).

### textDirection
no setter
[TextDirection] of the [BuildContext] which dictates the side of the screen the scrollbar appears in (the trailing side). Must be set prior to calling paint.

### thickness
no setter
Thickness of the scrollbar in its cross-axis in logical pixels. Mustn't be null.

### trackBorderColor
no setter
[Color] of the track border. Mustn't be null.

### trackColor
no setter
[Color] of the track. Mustn't be null.

### trackRadius
no setter
[Radius] of corners of the Scrollbar's track.

Scrollbar's track will be rectangular if [trackRadius] is null.

## 实例方法

### getThumbScrollOffset

```dart
double getThumbScrollOffset()
```

The thumb's corresponding scroll offset in the track.

### getTrackToScroll

```dart
double getTrackToScroll(double thumbOffsetLocal)
```

Convert between a thumb track position and the corresponding scroll position.

The `thumbOffsetLocal` argument is a position in the thumb track.

### hitTestInteractive

```dart
bool hitTestInteractive(
  Offset position,
  PointerDeviceKind kind, {
  bool forHover = false,
})
```

Same as hitTest, but includes some padding when the [PointerEvent] is caused by [PointerDeviceKind.touch] to make sure that the region isn't too small to be interacted with by the user.

The hit test area for hovering with [PointerDeviceKind.mouse] over the scrollbar also uses this extra padding. This is to make it easier to interact with the scrollbar by presenting it to the mouse for interaction based on proximity. When `forHover` is true, the larger hit test area will be used.

### hitTestOnlyThumbInteractive

```dart
bool hitTestOnlyThumbInteractive(
  Offset position,
  PointerDeviceKind kind,
)
```

Same as hitTestInteractive, but excludes the track portion of the scrollbar. Used to evaluate interactions with only the scrollbar thumb.

### update

```dart
void update(ScrollMetrics metrics, AxisDirection axisDirection)
```

Update with new [ScrollMetrics]. If the metrics change, the scrollbar will show and redraw itself based on these new metrics.

The scrollbar will remain on screen.

### updateThickness

```dart
void updateThickness(double nextThickness, Radius nextRadius)
```

Update and redraw with new scrollbar thickness and radius.

