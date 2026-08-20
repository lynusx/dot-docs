---
title: MaterialStateBorderSide
slug: MaterialStateBorderSide-typedef
---

```dart
@Deprecated(
  'Use WidgetStateBorderSide instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialStateBorderSide = WidgetStateBorderSide
```

Defines a [BorderSide] whose value depends on a set of [MaterialState]s which represent the interactive state of a component.

To use a [MaterialStateBorderSide], you should create a subclass of a [MaterialStateBorderSide] and override the abstract `resolve` method.

This class enables existing widget implementations with [BorderSide] properties to be extended to also effectively support `MaterialStateProperty<BorderSide>` property values. [MaterialStateBorderSide] should only be used with widgets that document their support, like [ActionChip.side].

<callout-box>

This example defines a subclass of [MaterialStateBorderSide], that resolves to a red border side when its widget is selected.

{@macro material_ui.dartpad_guide}

{@example /example/lib/material_state/material_state_border_side.0.dart#body}

</callout-box>

This class should only be used for parameters which are documented to take [MaterialStateBorderSide], otherwise only the default state will be used.

See also:

- [WidgetStateBorderSide], the non-Material version that can be used interchangeably with `MaterialStateBorderSide`.
