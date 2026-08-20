---
title: Radio
slug: Radio-class
---

A Material Design radio button.

This widget builds a [RawRadio] with a material UI.

Used to select between a number of mutually exclusive values. When one radio button in a group is selected, the other radio buttons in the group cease to be selected. The values are of type `T`, the type parameter of the [Radio] class. Enums are commonly used for this purpose.

This widget typically has a [RadioGroup] ancestor, which takes in a [RadioGroup.groupValue], and the [Radio] under it with matching [value] will be selected.

<callout-box>

Here is an example of Radio widgets wrapped in ListTiles, which is similar to what you could get with the RadioListTile widget.

The currently selected character is passed into `RadioGroup.groupValue`, which is maintained by the example's `State`. In this case, the first [Radio] will start off selected because `_character` is initialized to `SingingCharacter.lafayette`.

If the second radio button is pressed, the example's state is updated with `setState`, updating `_character` to `SingingCharacter.jefferson`. This causes the buttons to rebuild with the updated `RadioGroup.groupValue`, and therefore the selection of the second button.

Requires one of its ancestors to be a [Material] widget.

{@macro material_ui.dartpad_guide}

{@example /example/lib/radio/radio.0.dart#body}

</callout-box>

<callout-box>

Here is an example of how the you can override the default theme of a [Radio] with [WidgetStateProperty].

In this example:

- The first [Radio] uses a custom [fillColor] that changes depending on whether the radio button is selected.
- The second [Radio] applies a different [backgroundColor] based on its selection state.
- The third [Radio] customizes the [side] property to display a different border color when selected or unselected.

{@macro material_ui.dartpad_guide}

{@example /example/lib/radio/radio.1.dart#body}

</callout-box>

See also:

- [RadioListTile], which combines this widget with a [ListTile] so that you can give the radio button a label.
- [Slider], for selecting a value in a range.
- [Checkbox] and [Switch], for toggling a particular value on or off.
- <https://material.io/design/components/selection-controls.html#radio-buttons>

## 构造函数

### new

```dart
const Radio({
  super.key,
  required T value,
  T? groupValue,
  ValueChanged<T?>? onChanged,
  MouseCursor? mouseCursor,
  bool toggleable = false,
  Color? activeColor,
  WidgetStateProperty<Color?>? fillColor,
  Color? focusColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  FocusNode? focusNode,
  bool autofocus = false,
  bool? enabled,
  RadioGroupRegistry<T>? groupRegistry,
  WidgetStateProperty<Color?>? backgroundColor,
  BorderSide? side,
  WidgetStateProperty<double?>? innerRadius,
})
```

Creates a Material Design radio button.

This widget typically has a [RadioGroup] ancestor, which takes in a [RadioGroup.groupValue], and the [Radio] under it with matching [value] will be selected.

The [value] is required.

### adaptive

```dart
const Radio.adaptive({
  super.key,
  required T value,
  T? groupValue,
  ValueChanged<T?>? onChanged,
  MouseCursor? mouseCursor,
  bool toggleable = false,
  Color? activeColor,
  WidgetStateProperty<Color?>? fillColor,
  Color? focusColor,
  Color? hoverColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  FocusNode? focusNode,
  bool autofocus = false,
  bool useCupertinoCheckmarkStyle = false,
  bool? enabled,
  RadioGroupRegistry<T>? groupRegistry,
  WidgetStateProperty<Color?>? backgroundColor,
  BorderSide? side,
  WidgetStateProperty<double?>? innerRadius,
})
```

Creates an adaptive [Radio] based on whether the target platform is iOS or macOS, following Material design's [Cross-platform guidelines](https://material.io/design/platform-guidance/cross-platform-adaptation.html).

On iOS and macOS, this constructor creates a [CupertinoRadio], which has matching functionality and presentation as Material checkboxes, and are the graphics expected on iOS. On other platforms, this creates a Material design [Radio].

If a [CupertinoRadio] is created, the following parameters are ignored: [mouseCursor], [fillColor], [hoverColor], [overlayColor], [splashRadius], [materialTapTargetSize], [visualDensity].

[useCupertinoCheckmarkStyle] is used only if a [CupertinoRadio] is created.

The target platform is based on the current [Theme]: [ThemeData.platform].

## 实例属性

### activeColor

The color to use when this radio button is selected.

Defaults to [ColorScheme.secondary].

If [fillColor] returns a non-null color in the [WidgetState.selected] state, it will be used instead of this color.

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### backgroundColor

{@template material_ui.Radio.backgroundColor}
The color of the background of the radio button, in all [WidgetState]s.

Resolves in the following states:

- [WidgetState.selected].
- [WidgetState.hovered].
- [WidgetState.focused].
- [WidgetState.disabled].
  {@endtemplate}

If null, then the ambient [RadioThemeData.backgroundColor] is used. If that is also null the default value is transparent in all states.

### enabled

{@macro cupertino_ui.Radio.enabled}

### fillColor

{@template material_ui.radio.fillColor}
The color that fills the radio button, in all [WidgetState]s.

Resolves in the following states:

- [WidgetState.selected].
- [WidgetState.hovered].
- [WidgetState.focused].
- [WidgetState.disabled].

<callout-box>

This example resolves the [fillColor] based on the current [WidgetState] of the [Radio], providing a different [Color] when it is [WidgetState.disabled].

```dart
Radio<int>(
  value: 1,
  fillColor: WidgetStateProperty.resolveWith<Color>((Set<WidgetState> states) {
    if (states.contains(WidgetState.disabled)) {
      return Colors.orange.withValues(alpha: .32);
    }
    return Colors.orange;
  })
)
```

</callout-box>
{@endtemplate}

If null, then the value of [activeColor] is used in the selected state. If that is also null, then the value of [RadioThemeData.fillColor] is used. If that is also null and [ThemeData.useMaterial3] is false, then [ThemeData.disabledColor] is used in the disabled state, [ColorScheme.secondary] is used in the selected state, and [ThemeData.unselectedWidgetColor] is used in the default state; if [ThemeData.useMaterial3] is true, then [ColorScheme.onSurface] is used in the disabled state, [ColorScheme.primary] is used in the selected state and [ColorScheme.onSurfaceVariant] is used in the default state.

### focusColor

The color for the radio's [Material] when it has the input focus.

If [overlayColor] returns a non-null color in the [WidgetState.focused] state, it will be used instead.

If null, then the value of [RadioThemeData.overlayColor] is used in the focused state. If that is also null, then the value of [ThemeData.focusColor] is used.

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### groupRegistry

{@macro flutter.widget.RawRadio.groupRegistry}

Unless provided, the [BuildContext] will be used to look up the ancestor [RadioGroupRegistry].

### groupValue

{@macro cupertino_ui.Radio.groupValue}

### hoverColor

{@template material_ui.radio.hoverColor}
The color for the radio's [Material] when a pointer is hovering over it.

If [overlayColor] returns a non-null color in the [WidgetState.hovered] state, it will be used instead.
{@endtemplate}

If null, then the value of [RadioThemeData.overlayColor] is used in the hovered state. If that is also null, then the value of [ThemeData.hoverColor] is used.

### innerRadius

{@template material_ui.Radio.innerRadius}
The radius of the inner circle of the radio button, in all [WidgetState]s.

Resolves in the following states:

- [WidgetState.hovered].
- [WidgetState.focused].
- [WidgetState.disabled].
  {@endtemplate}

If null, then the ambient [RadioThemeData.innerRadius] is used. If that is also null, the default value is `4.5` in all states.

### materialTapTargetSize

{@template material_ui.radio.materialTapTargetSize}
Configures the minimum size of the tap target.
{@endtemplate}

If null, then the value of [RadioThemeData.materialTapTargetSize] is used. If that is also null, then the value of [ThemeData.materialTapTargetSize] is used.

See also:

- [MaterialTapTargetSize], for a description of how this affects tap targets.

### mouseCursor

{@macro flutter.widget.RawRadio.mouseCursor}

If null, the value of [RadioThemeData.mouseCursor] is used. If that is also null, [WidgetStateMouseCursor.adaptiveClickable] is used.

### onChanged

{@macro cupertino_ui.Radio.onChanged}

For example:

```dart
Radio<SingingCharacter>(
  value: SingingCharacter.lafayette,
  // ignore: deprecated_member_use
  groupValue: _character,
  // ignore: deprecated_member_use
  onChanged: (SingingCharacter? newValue) {
    setState(() {
      _character = newValue;
    });
  },
)
```

This is deprecated, use [RadioGroup] to handle value change instead.

### overlayColor

{@template material_ui.radio.overlayColor}
The color for the radio's [Material].

Resolves in the following states:

- [WidgetState.pressed].
- [WidgetState.selected].
- [WidgetState.hovered].
- [WidgetState.focused].
  {@endtemplate}

If null, then the value of [activeColor] with alpha [kRadialReactionAlpha], [focusColor] and [hoverColor] is used in the pressed, focused and hovered state. If that is also null, the value of [RadioThemeData.overlayColor] is used. If that is also null, then in Material 2, the value of [ColorScheme.secondary] with alpha [kRadialReactionAlpha], [ThemeData.focusColor] and [ThemeData.hoverColor] is used in the pressed, focused and hovered state. In Material3, the default values are:

- selected
- pressed - Theme.colorScheme.onSurface(0.1)
- hovered - Theme.colorScheme.primary(0.08)
- focused - Theme.colorScheme.primary(0.1)
- pressed - Theme.colorScheme.primary(0.1)
- hovered - Theme.colorScheme.onSurface(0.08)
- focused - Theme.colorScheme.onSurface(0.1)

### side

{@template material_ui.Radio.side}
The side for the circular border of the radio button, in all [WidgetState]s.

This property can be a [BorderSide] or a [WidgetStateBorderSide] to leverage widget state resolution.

Resolves in the following states:

- [WidgetState.selected].
- [WidgetState.hovered].
- [WidgetState.focused].
- [WidgetState.disabled].
  {@endtemplate}

If null, then the ambient [RadioThemeData.side] is used. If that is also null, the default value is a border using the fill color.

### splashRadius

{@template material_ui.radio.splashRadius}
The splash radius of the circular [Material] ink response.
{@endtemplate}

If null, then the value of [RadioThemeData.splashRadius] is used. If that is also null, then [kRadialReactionRadius] is used.

### toggleable

{@macro flutter.widget.RawRadio.toggleable}

<callout-box>

This example shows how to enable deselecting a radio button by setting the [toggleable] attribute.

{@macro material_ui.dartpad_guide}

{@example /example/lib/radio/radio.toggleable.0.dart#body}

</callout-box>

### useCupertinoCheckmarkStyle

Controls whether the checkmark style is used in an iOS-style radio.

Only usable under the [Radio.adaptive] constructor. If set to true, on Apple platforms the radio button will appear as an iOS styled checkmark. Controls the [CupertinoRadio] through [CupertinoRadio.useCheckmarkStyle].

Defaults to false.

### value

{@macro flutter.widget.RawRadio.value}

### visualDensity

{@template material_ui.radio.visualDensity}
Defines how compact the radio's layout will be.
{@endtemplate}

{@macro material_ui.themedata.visualDensity}

If null, then the value of [RadioThemeData.visualDensity] is used. If that is also null, then the value of [ThemeData.visualDensity] is used.

See also:

- [ThemeData.visualDensity], which specifies the [visualDensity] for all widgets within a [Theme].
