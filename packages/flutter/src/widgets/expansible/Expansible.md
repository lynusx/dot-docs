---
title: Expansible
slug: Expansible-class
---

A [StatefulWidget] that expands and collapses.

An [Expansible] consists of a header, which is always shown, and a body, which is hidden in its collapsed state and shown in its expanded state.

The [Expansible] is expanded or collapsed with an animation driven by an [AnimationController]. When the widget is expanded, the height of its body animates from 0 to its fully expanded height.

This widget is typically used with [ListView] to create an "expand / collapse" list entry. When used with scrolling widgets like [ListView], a unique [PageStorageKey] must be specified as the [key], to enable the [Expansible] to save and restore its expanded state when it is scrolled in and out of view.

Provide [headerBuilder] and [bodyBuilder] callbacks to build the header and body widgets. An additional [expansibleBuilder] callback can be provided to further customize the layout of the widget.

The [Expansible] does not inherently toggle the expansion state. To toggle the expansion state, call [ExpansibleController.expand] and [ExpansibleController.collapse] as needed, most typically when the header returned in [headerBuilder] is tapped.

{@tool dartpad}
This example demonstrates how to use the [Expansible] widget and how an [ExpansibleController] can be used to programmatically expand or collapse it.

** See code in examples/api/lib/material/expansible/expansible.0.dart **
{@end-tool}

See also:

- [ExpansionTile], a Material-styled widget that expands and collapses.

## 构造函数

### new

```dart
const Expansible({
  Key? key,
  required ExpansibleComponentBuilder headerBuilder,
  required ExpansibleComponentBuilder bodyBuilder,
  required ExpansibleController controller,
  ExpansibleBuilder expansibleBuilder = _defaultExpansibleBuilder,
  AnimationStyle? animationStyle,
  Duration duration = const Duration(milliseconds: 200),
  Curve curve = Curves.ease,
  Curve? reverseCurve,
  bool maintainState = true,
})
```

Creates an instance of [Expansible].

## 实例属性

### animationStyle
Used to override the expansion animation curve and duration.

If [AnimationStyle.duration] is provided, it will be used instead of [duration]. If not provided, [duration] is used, which defaults to 200ms.

If [AnimationStyle.curve] is provided, it will be used to override [curve]. If it is null, then [curve] will be used. Otherwise, defaults to [Curves.ease].

If [AnimationStyle.reverseCurve] is provided, it will be used to override [reverseCurve]. If it is null, then [reverseCurve] will be used.

To disable the theme animation, use [AnimationStyle.noAnimation].

### bodyBuilder
Builds the collapsible body.

When this widget is expanded, the height of its body animates from 0 to its fully extended height.

### controller
Expands and collapses the widget.

The controller manages the expansion state and toggles the expansion.

### curve
The curve of the expansion animation.

Defaults to [Curves.ease].

This property is deprecated, use [animationStyle] instead.

### duration
The duration of the expansion animation.

Defaults to a duration of 200ms.

This property is deprecated, use [animationStyle] instead.

### expansibleBuilder
Builds the widget with the results of [headerBuilder] and [bodyBuilder].

Defaults to placing the header and body in a [Column].

### headerBuilder
Builds the always-displayed header.

Many use cases involve toggling the expansion state when this header is tapped. To toggle the expansion state, call [ExpansibleController.expand] or [ExpansibleController.collapse].

### maintainState
Whether the state of the body is maintained when the widget expands or collapses.

If true, the body is kept in the tree while the widget is collapsed. Otherwise, the body is removed from the tree when the widget is collapsed and recreated upon expansion.

Defaults to true.

### reverseCurve
The reverse curve of the expansion animation.

If null, uses [curve] in both directions.

This property is deprecated, use [animationStyle] instead.

