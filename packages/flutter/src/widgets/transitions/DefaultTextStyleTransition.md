---
title: DefaultTextStyleTransition
slug: DefaultTextStyleTransition-class
---

Animated version of a [DefaultTextStyle] that animates the different properties of its [TextStyle].

{@tool dartpad}
The following code implements the [DefaultTextStyleTransition] that shows a transition between thick blue font and thin red font.

** See code in examples/api/lib/widgets/transitions/default_text_style_transition.0.dart **
{@end-tool}

See also:

- [AnimatedDefaultTextStyle], which animates changes in text style without taking an explicit [Animation] argument.
- [DefaultTextStyle], which also defines a [TextStyle] for its descendants but is not animated.

## 构造函数

### new

```dart
const DefaultTextStyleTransition({
  Key? key,
  required Animation<TextStyle> style,
  required Widget child,
  TextAlign? textAlign,
  bool softWrap = true,
  TextOverflow overflow = TextOverflow.clip,
  int? maxLines,
})
```

Creates an animated [DefaultTextStyle] whose [TextStyle] animation updates the widget.

## 实例属性

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### maxLines
An optional maximum number of lines for the text to span, wrapping if necessary.

See [DefaultTextStyle.maxLines] for more details.

### overflow
How visual overflow should be handled.

### softWrap
Whether the text should break at soft line breaks.

See [DefaultTextStyle.softWrap] for more details.

### style
no setter
The animation that controls the descendants' text style.

### textAlign
How the text should be aligned horizontally.

