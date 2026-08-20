---
title: RadioMenuButton
slug: RadioMenuButton-class
---

A menu item that combines a [Radio] widget with a [MenuItemButton].

To style the radio button separately from the overall button, add a [RadioTheme] ancestor.

<callout-box>

This example shows a menu with three radio buttons with shortcuts that changes the background color of the body when the buttons are selected.

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/radio_menu_button.0.dart#body}

</callout-box>

See also:

- [MenuBar], a widget that creates a menu bar of cascading menu items.
- [MenuAnchor], a widget that defines a region which can host a cascading menu.

## 构造函数

### new

```dart
const RadioMenuButton({
  super.key,
  required T value,
  required T? groupValue,
  required ValueChanged<T?>? onChanged,
  bool toggleable = false,
  ValueChanged<bool>? onHover,
  ValueChanged<bool>? onFocusChange,
  FocusNode? focusNode,
  MenuSerializableShortcut? shortcut,
  ButtonStyle? style,
  MaterialStatesController? statesController,
  Clip clipBehavior = Clip.none,
  Widget? trailingIcon,
  bool closeOnActivate = true,
  required Widget? child,
})
```

Creates a const [RadioMenuButton].

The [child] attribute is required.

## 实例属性

### child

The widget displayed in the center of this button.

Typically this is the button's label, using a [Text] widget.

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

Defaults to [Clip.none].

### closeOnActivate

{@macro material_ui.menu_anchor.closeOnActivate}

### enabled

no setter
Whether the button is enabled or disabled.

To enable a button, set its [onChanged] property to a non-null value.

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### groupValue

The currently selected value for a group of radio buttons.

This radio button is considered selected if its [value] matches the [groupValue].

### onChanged

Called when the user selects this radio button.

The radio button passes [value] as a parameter to this callback. The radio button does not actually change state until the parent widget rebuilds the radio button with the new [groupValue].

If null, the radio button will be displayed as disabled.

The provided callback will not be invoked if this radio button is already selected.

The callback provided to [onChanged] should update the state of the parent [StatefulWidget] using the [State.setState] method, so that the parent gets rebuilt; for example:

```dart
RadioMenuButton<SingingCharacter>(
  value: SingingCharacter.lafayette,
  groupValue: _character,
  onChanged: (SingingCharacter? newValue) {
    setState(() {
      _character = newValue;
    });
  },
  child: const Text('Lafayette'),
)
```

### onFocusChange

Handler called when the focus changes.

Called with true if this widget's node gains focus, and false if it loses focus.

### onHover

Called when a pointer enters or exits the button response area.

The value passed to the callback is true if a pointer has entered button area and false if a pointer has exited.

### shortcut

The optional shortcut that selects this [MenuItemButton].

{@macro material_ui.MenuBar.shortcuts_note}

### statesController

{@macro material_ui.inkwell.statesController}

### style

Customizes this button's appearance.

Non-null properties of this style override the corresponding properties in [MenuItemButton.themeStyleOf] and [MenuItemButton.defaultStyleOf]. [WidgetStateProperty]s that resolve to non-null values will similarly override the corresponding [WidgetStateProperty]s in [MenuItemButton.themeStyleOf] and [MenuItemButton.defaultStyleOf].

Null by default.

### toggleable

Set to true if this radio button is allowed to be returned to an indeterminate state by selecting it again when selected.

To indicate returning to an indeterminate state, [onChanged] will be called with null.

If true, [onChanged] is called with [value] when selected while [groupValue] != [value], and with null when selected again while [groupValue] == [value].

If false, [onChanged] will be called with [value] when it is selected while [groupValue] != [value], and only by selecting another radio button in the group (i.e. changing the value of [groupValue]) can this radio button be unselected.

The default is false.

### trailingIcon

An optional icon to display after the [child] label.

### value

The value represented by this radio button.

This radio button is considered selected if its [value] matches the [groupValue].
