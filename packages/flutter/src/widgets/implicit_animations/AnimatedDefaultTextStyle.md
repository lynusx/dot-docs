---
title: AnimatedDefaultTextStyle
slug: AnimatedDefaultTextStyle-class
---

Animated version of [DefaultTextStyle] which automatically transitions the default text style (the text style to apply to descendant [Text] widgets without explicit style) over a given duration whenever the given style changes.

The [textAlign], [softWrap], [overflow], [maxLines], [textWidthBasis] and [textHeightBehavior] properties are not animated and take effect immediately when changed.

Here's an illustration of what using this widget looks like, using a [curve] of [Curves.elasticInOut].
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_default_text_style.mp4}

For the animation, you can choose a [curve] as well as a [duration] and the widget will automatically animate to the new default text style. If you require more control over the animation (e.g. if you want to stop it mid-animation), consider using a [DefaultTextStyleTransition] instead, which takes a provided [Animation] as argument. While that allows you to fine-tune the animation, it also requires more development overhead as you have to manually manage the lifecycle of the underlying [AnimationController].

## 构造函数

### new

```dart
const AnimatedDefaultTextStyle({
  Key? key,
  required Widget child,
  required TextStyle style,
  TextAlign? textAlign,
  bool softWrap = true,
  TextOverflow overflow = TextOverflow.clip,
  int? maxLines,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  ui.TextHeightBehavior? textHeightBehavior,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

Creates a widget that animates the default text style implicitly.

## 实例属性

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### maxLines
An optional maximum number of lines for the text to span, wrapping if necessary.

This property takes effect immediately when changed, it is not animated.

See [DefaultTextStyle.maxLines] for more details.

### overflow
How visual overflow should be handled.

This property takes effect immediately when changed, it is not animated.

### softWrap
Whether the text should break at soft line breaks.

This property takes effect immediately when changed, it is not animated.

See [DefaultTextStyle.softWrap] for more details.

### style
The target text style.

When this property is changed, the style will be animated over [duration] time.

### textAlign
How the text should be aligned horizontally.

This property takes effect immediately when changed, it is not animated.

### textHeightBehavior
{@macro dart.ui.textHeightBehavior}

### textWidthBasis
The strategy to use when calculating the width of the Text.

See [TextWidthBasis] for possible values and their implications.

