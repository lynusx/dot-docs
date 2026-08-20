---
title: CheckboxMenuButton
slug: CheckboxMenuButton-class
---

A menu item that combines a [Checkbox] widget with a [MenuItemButton].

To style the checkbox separately from the button, add a [CheckboxTheme] ancestor.

<callout-box>

This example shows a menu with a checkbox that shows a message in the body of the app if checked.

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/checkbox_menu_button.0.dart#body}

</callout-box>

See also:

- [MenuBar], a widget that creates a menu bar of cascading menu items.
- [MenuAnchor], a widget that defines a region which can host a cascading menu.

## 构造函数

### new

```dart
const CheckboxMenuButton({
  super.key,
  required bool? value,
  bool tristate = false,
  bool isError = false,
  required ValueChanged<bool?>? onChanged,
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

Creates a const [CheckboxMenuButton].

The [child], [value], and [onChanged] attributes are required.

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

### isError

True if this checkbox wants to show an error state.

The checkbox will have different default container color and check color when this is true. This is only used when [ThemeData.useMaterial3] is set to true.

Defaults to false.

### onChanged

Called when the value of the checkbox should change.

The checkbox passes the new value to the callback but does not actually change state until the parent widget rebuilds the checkbox with the new value.

If this callback is null, the menu item will be displayed as disabled and will not respond to input gestures.

When the checkbox is tapped, if [tristate] is false (the default) then the [onChanged] callback will be applied to `!value`. If [tristate] is true this callback cycle from false to true to null and then back to false again.

The callback provided to [onChanged] should update the state of the parent [StatefulWidget] using the [State.setState] method, so that the parent gets rebuilt; for example:

```dart
CheckboxMenuButton(
  value: _throwShotAway,
  child: const Text('THROW'),
  onChanged: (bool? newValue) {
    setState(() {
      _throwShotAway = newValue!;
    });
  },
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

### trailingIcon

An optional icon to display after the [child] label.

### tristate

If true, then the checkbox's [value] can be true, false, or null.

[CheckboxMenuButton] displays a dash when its value is null.

When a tri-state checkbox ([tristate] is true) is tapped, its [onChanged] callback will be applied to true if the current value is false, to null if value is true, and to false if value is null (i.e. it cycles through false => true => null => false when tapped).

If tristate is false (the default), [value] must not be null.

### value

Whether this checkbox is checked.

When [tristate] is true, a value of null corresponds to the mixed state. When [tristate] is false, this value must not be null.
