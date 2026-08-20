---
title: MaterialStateProperty
slug: MaterialStateProperty-typedef
---

```dart
@Deprecated(
  'Use WidgetStateProperty instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialStateProperty<T> = WidgetStateProperty<T>
```

Interface for classes that [resolve] to a value of type `T` based on a widget's interactive "state", which is defined as a set of [MaterialState]s.

Learn more about [WidgetStateProperty] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=CylXr3AF3uU).

Material state properties represent values that depend on a widget's material "state". The state is encoded as a set of [MaterialState] values, like [WidgetState.focused], [WidgetState.hovered], [WidgetState.pressed]. For example the [InkWell.overlayColor] defines the color that fills the ink well when it's pressed (the "splash color"), focused, or hovered. The [InkWell] uses the overlay color's [resolve] method to compute the color for the ink well's current state.

[ButtonStyle], which is used to configure the appearance of buttons like [TextButton], [ElevatedButton], and [OutlinedButton], has many material state properties. The button widgets keep track of their current material state and [resolve] the button style's material state properties when their value is needed.

<callout-box>

This example shows how you can override the default text and icon color (the "foreground color") of a [TextButton] with a [MaterialStateProperty]. In this example, the button's text color will be `Colors.blue` when the button is being pressed, hovered, or focused. Otherwise, the text color will be `Colors.red`.

{@macro material_ui.dartpad_guide}

{@example /example/lib/material_state/material_state_property.0.dart#body}

</callout-box>

See also:

- [WidgetStateProperty], the non-Material version that can be used interchangeably with `MaterialStateProperty`.
  {@macro material_ui.MaterialStateProperty.implementations}
