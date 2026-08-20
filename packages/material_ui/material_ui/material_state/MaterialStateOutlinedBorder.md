---
title: MaterialStateOutlinedBorder
slug: MaterialStateOutlinedBorder-typedef
---

```dart
@Deprecated(
  'Use WidgetStateOutlinedBorder instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialStateOutlinedBorder = WidgetStateOutlinedBorder
```

Defines an [OutlinedBorder] whose value depends on a set of [MaterialState]s which represent the interactive state of a component.

To use a [MaterialStateOutlinedBorder], you should create a subclass of an [OutlinedBorder] and implement [MaterialStateOutlinedBorder]'s abstract `resolve` method.

<callout-box>

This example defines a subclass of [RoundedRectangleBorder] and an implementation of [MaterialStateOutlinedBorder], that resolves to [RoundedRectangleBorder] when its widget is selected.

{@macro material_ui.dartpad_guide}

{@example /example/lib/material_state/material_state_outlined_border.0.dart#body}

</callout-box>

This class should only be used for parameters which are documented to take [MaterialStateOutlinedBorder], otherwise only the default state will be used.

See also:

- [WidgetStateOutlinedBorder], the non-Material version that can be used interchangeably with `MaterialStateOutlinedBorder`.
- [ShapeBorder] the base class for shape outlines.
