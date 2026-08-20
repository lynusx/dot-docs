---
title: CupertinoRadio
slug: CupertinoRadio-class
---

A widget that builds a [RawRadio] with a macOS-style UI.

Learn more about [CupertinoRadio] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=D0xwcz2IqAY).

Used to select between a number of mutually exclusive values. When one radio button in a group is selected, the other radio buttons in the group are deselected. The values are of type `T`, the type parameter of the [CupertinoRadio] class. Enums are commonly used for this purpose.

This widget typically has a [RadioGroup] ancestor, which takes in a [RadioGroup.groupValue], and the [CupertinoRadio] under it with matching [value] will be selected.

<callout-box>

Here is an example of CupertinoRadio widgets wrapped in CupertinoListTiles.

The currently selected character is passed into `RadioGroup.groupValue`, which is maintained by the example's `State`. In this case, the first [CupertinoRadio] will start off selected because `_character` is initialized to `SingingCharacter.lafayette`.

If the second radio button is pressed, the example's state is updated with `setState`, updating `_character` to `SingingCharacter.jefferson`. This causes the buttons to rebuild with the updated `RadioGroup.groupValue`, and therefore the selection of the second button.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/radio/cupertino_radio.0.dart#body}

</callout-box>

See also:

- [CupertinoSlider], for selecting a value in a range.
- [CupertinoCheckbox] and [CupertinoSwitch], for toggling a particular value on or off.
- [Radio], the Material Design equivalent.
- <https://developer.apple.com/design/human-interface-guidelines/components/selection-and-input/toggles/>

## 构造函数

### new

```dart
const CupertinoRadio({
  super.key,
  required T value,
  T? groupValue,
  ValueChanged<T?>? onChanged,
  MouseCursor? mouseCursor,
  bool toggleable = false,
  Color? activeColor,
  Color? inactiveColor,
  Color? fillColor,
  Color? focusColor,
  FocusNode? focusNode,
  bool autofocus = false,
  bool useCheckmarkStyle = false,
  bool? enabled,
  RadioGroupRegistry<T>? groupRegistry,
})
```

Creates a macOS-styled radio button.

The following arguments are required:

- [value] and [groupValue] together determine whether the radio button is selected.
- [onChanged] is called when the user selects this radio button.

## 实例属性

### activeColor

The color to use when this radio button is selected.

Defaults to [CupertinoColors.activeBlue].

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### enabled

{@template cupertino_ui.Radio.enabled}
Whether this widget is interactive.

If not provided, this widget will be interactable if one of the following is true:

- A [onChanged] is provided.
- Having a [RadioGroup] with the same type T above this widget.
- A [groupRegistry] is provided.

If this is set to true, one of the above condition must also be true. Otherwise, an assertion error is thrown.
{@endtemplate}

### fillColor

The color that fills the inner circle of the radio button when selected.

Defaults to [CupertinoColors.white].

### focusColor

The color for the radio's border when it has the input focus.

If null, then a paler form of the [activeColor] will be used.

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### groupRegistry

{@macro flutter.widget.RawRadio.groupRegistry}

Unless provided, the [BuildContext] will be used to look up the ancestor [RadioGroupRegistry].

### groupValue

{@template cupertino_ui.Radio.groupValue}
The currently selected value for a group of radio buttons.

This radio button is considered selected if its [value] matches the [groupValue].

This is deprecated, use [RadioGroup] to manage group value instead.
{@endtemplate}

### inactiveColor

The color to use when this radio button is not selected.

Defaults to [CupertinoColors.white].

### mouseCursor

{@macro flutter.widget.RawRadio.mouseCursor}

If null, then [SystemMouseCursors.basic] is used when this radio button is disabled. When this radio button is enabled, [SystemMouseCursors.click] is used on Web, and [SystemMouseCursors.basic] is used on other platforms.

See also:

- [WidgetStateMouseCursor], a [MouseCursor] that implements `WidgetStateProperty` which is used in APIs that need to accept either a [MouseCursor] or a [WidgetStateProperty<MouseCursor>].

### onChanged

{@template cupertino_ui.Radio.onChanged}
Called when the user selects this radio button.

The radio button passes [value] as a parameter to this callback. The radio button does not actually change state until the parent widget rebuilds the radio button with the new [groupValue].

If null, the radio button will be displayed as disabled.

The provided callback will not be invoked if this radio button is already selected and [toggleable] is not set to true.

If the [toggleable] is set to true, tapping a already selected radio will invoke this callback with `null` as value.

The callback provided to [onChanged] should update the state of the parent [StatefulWidget] using the [State.setState] method, so that the parent gets rebuilt.
{@endtemplate}

For example:

```dart
CupertinoRadio<SingingCharacter>(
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

### toggleable

{@macro flutter.widget.RawRadio.toggleable}

<callout-box>

This example shows how to enable deselecting a radio button by setting the [toggleable] attribute.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/radio/cupertino_radio.toggleable.0.dart#body}

</callout-box>

### useCheckmarkStyle

Controls whether the radio displays in a checkbox style or the default iOS radio style.

Defaults to false.

### value

{@macro flutter.widget.RawRadio.value}
