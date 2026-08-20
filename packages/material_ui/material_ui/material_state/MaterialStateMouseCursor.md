---
title: MaterialStateMouseCursor
slug: MaterialStateMouseCursor-typedef
---

```dart
@Deprecated(
  'Use WidgetStateMouseCursor instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialStateMouseCursor = WidgetStateMouseCursor
```

Defines a [MouseCursor] whose value depends on a set of [MaterialState]s which represent the interactive state of a component.

This kind of [MouseCursor] is useful when the set of interactive actions a widget supports varies with its state. For example, a mouse pointer hovering over a disabled [ListTile] should not display [SystemMouseCursors.click], since a disabled list tile doesn't respond to mouse clicks. [ListTile]'s default mouse cursor is a [MaterialStateMouseCursor.clickable], which resolves to [SystemMouseCursors.basic] when the button is disabled.

To use a [MaterialStateMouseCursor], you should create a subclass of [MaterialStateMouseCursor] and implement the abstract `resolve` method.

<callout-box>

This example defines a mouse cursor that resolves to [SystemMouseCursors.forbidden] when its widget is disabled.

{@macro material_ui.dartpad_guide}

{@example /example/lib/material_state/material_state_mouse_cursor.0.dart#body}

</callout-box>

This class should only be used for parameters which are documented to take [MaterialStateMouseCursor], otherwise only the default state will be used.

See also:

- [WidgetStateMouseCursor], the non-Material version that can be used interchangeably with `MaterialStateMouseCursor`.
- [MouseCursor] for introduction on the mouse cursor system.
- [SystemMouseCursors], which defines cursors that are supported by native platforms.
