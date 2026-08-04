---
title: WidgetState
slug: WidgetState-enum
---

Interactive states that some of the widgets can take on when receiving input from the user.

States are defined by https://m3.material.io/foundations/interaction/states, but are not limited to the Material design system or library.

Some widgets track their current state in a `Set<WidgetState>`.

See also:

- [MaterialState], the Material specific version of `WidgetState`.
- [WidgetStateProperty], an interface for objects that "resolve" to different values depending on a widget's state.
{@template flutter.widgets.WidgetStateProperty.implementations}
- [WidgetStateColor], a [Color] that implements `WidgetStateProperty` which is used in APIs that need to accept either a [Color] or a `WidgetStateProperty<Color>`.
- [WidgetStateMouseCursor], a [MouseCursor] that implements `WidgetStateProperty` which is used in APIs that need to accept either a [MouseCursor] or a [WidgetStateProperty<MouseCursor>].
- [WidgetStateOutlinedBorder], an [OutlinedBorder] that implements `WidgetStateProperty` which is used in APIs that need to accept either an [OutlinedBorder] or a [WidgetStateProperty<OutlinedBorder>].
- [WidgetStateBorderSide], a [BorderSide] that implements `WidgetStateProperty` which is used in APIs that need to accept either a [BorderSide] or a [WidgetStateProperty<BorderSide>].
- [WidgetStateTextStyle], a [TextStyle] that implements `WidgetStateProperty` which is used in APIs that need to accept either a [TextStyle] or a [WidgetStateProperty<TextStyle>].
{@endtemplate}

## 枚举值

### hovered
The state when the user drags their mouse cursor over the given widget.

See: https://material.io/design/interaction/states.html#hover.

### focused
The state when the user navigates with the keyboard to a given widget.

This can also sometimes be triggered when a widget is tapped. For example, when a [TextField] is tapped, it becomes [focused].

See: https://material.io/design/interaction/states.html#focus.

### pressed
The state when the user is actively pressing down on the given widget.

See: https://material.io/design/interaction/states.html#pressed.

### dragged
The state when this widget is being dragged from one place to another by the user.

https://material.io/design/interaction/states.html#dragged.

### selected
The state when this item has been selected.

This applies to things that can be toggled (such as chips and checkboxes) and things that are selected from a set of options (such as tabs and radio buttons).

See: https://material.io/design/interaction/states.html#selected.

### scrolledUnder
The state when this widget overlaps the content of a scrollable below.

Used by [AppBar] to indicate that the primary scrollable's content has scrolled up and behind the app bar.

### disabled
The state when this widget is disabled and cannot be interacted with.

Disabled widgets should not respond to hover, focus, press, or drag interactions.

See: https://material.io/design/interaction/states.html#disabled.

### error
The state when the widget has entered some form of invalid state.

See https://material.io/design/interaction/states.html#usage.

