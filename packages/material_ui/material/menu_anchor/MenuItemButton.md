---
title: MenuItemButton
slug: MenuItemButton-class
---

A button for use in a [MenuBar], in a menu created with [MenuAnchor], or on its own, that can be activated by click or keyboard navigation.

This widget represents a leaf entry in a menu hierarchy that is typically part of a [MenuBar], but may be used independently, or as part of a menu created with a [MenuAnchor].

{@macro flutter.material.MenuBar.shortcuts_note}

See also:

- [MenuBar], a class that creates a top level menu bar in a Material Design style.
- [MenuAnchor], a widget that creates a region with a submenu and shows it when requested.
- [SubmenuButton], a menu item similar to this one which manages a submenu.
- [PlatformMenuBar], which creates a menu bar that is rendered by the host platform instead of by Flutter (on macOS, for example).
- [ShortcutRegistry], a registry of shortcuts that apply for the entire application.
- [VoidCallbackIntent], to define intents that will call a [VoidCallback] and work with the [Actions] and [Shortcuts] system.
- [CallbackShortcuts] to define shortcuts that call a callback without involving [Actions].

## 构造函数

### new

```dart
const MenuItemButton({
  Key? key,
  VoidCallback? onPressed,
  ValueChanged<bool>? onHover,
  bool requestFocusOnHover = true,
  ValueChanged<bool>? onFocusChange,
  FocusNode? focusNode,
  bool autofocus = false,
  MenuSerializableShortcut? shortcut,
  String? semanticsLabel,
  ButtonStyle? style,
  MaterialStatesController? statesController,
  Clip clipBehavior = Clip.none,
  Widget? leadingIcon,
  Widget? trailingIcon,
  bool closeOnActivate = true,
  Axis overflowAxis = Axis.horizontal,
  Widget? child,
})
```

Creates a const [MenuItemButton].

The [child] attribute is required.

## 静态方法

### styleFrom

```dart
ButtonStyle styleFrom({
  Color? foregroundColor,
  Color? backgroundColor,
  Color? disabledForegroundColor,
  Color? disabledBackgroundColor,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? iconColor,
  double? iconSize,
  Color? disabledIconColor,
  TextStyle? textStyle,
  Color? overlayColor,
  double? elevation,
  EdgeInsetsGeometry? padding,
  Size? minimumSize,
  Size? fixedSize,
  Size? maximumSize,
  MouseCursor? enabledMouseCursor,
  MouseCursor? disabledMouseCursor,
  BorderSide? side,
  OutlinedBorder? shape,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? tapTargetSize,
  Duration? animationDuration,
  bool? enableFeedback,
  AlignmentGeometry? alignment,
  InteractiveInkFeatureFactory? splashFactory,
})
```

A static convenience method that constructs a [MenuItemButton]'s [ButtonStyle] given simple values.

The [foregroundColor] color is used to create a [WidgetStateProperty] [ButtonStyle.foregroundColor] value. Specify a value for [foregroundColor] to specify the color of the button's icons. Use [backgroundColor] for the button's background fill color. Use [disabledForegroundColor] and [disabledBackgroundColor] to specify the button's disabled icon and fill color.

Similarly, the [enabledMouseCursor] and [disabledMouseCursor] parameters are used to construct [ButtonStyle.mouseCursor].

The [iconColor], [disabledIconColor] are used to construct [ButtonStyle.iconColor] and [iconSize] is used to construct [ButtonStyle.iconSize].

All of the other parameters are either used directly or used to create a [WidgetStateProperty] with a single value for all states.

All parameters default to null, by default this method returns a [ButtonStyle] that doesn't override anything.

For example, to override the default foreground color for a [MenuItemButton], as well as its overlay color, with all of the standard opacity adjustments for the pressed, focused, and hovered states, one could write:

```dart
MenuItemButton(
  leadingIcon: const Icon(Icons.pets),
  style: MenuItemButton.styleFrom(foregroundColor: Colors.green),
  onPressed: () {
    // ...
  },
  child: const Text('Button Label'),
),
```

## 实例属性

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### child

The widget displayed in the center of this button.

Typically this is the button's label, using a [Text] widget.

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.none].

### closeOnActivate

{@template flutter.material.menu_anchor.closeOnActivate}
Determines if the menu will be closed when a [MenuItemButton] is pressed.

Defaults to true.
{@endtemplate}

### enabled

no setter
Whether the button is enabled or disabled.

To enable a button, set its [onPressed] property to a non-null value.

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### leadingIcon

An optional icon to display before the [child] label.

### onFocusChange

Handler called when the focus changes.

Called with true if this widget's node gains focus, and false if it loses focus.

### onHover

Called when a pointer enters or exits the button response area.

The value passed to the callback is true if a pointer has entered button area and false if a pointer has exited.

### onPressed

Called when the button is tapped or otherwise activated.

If this callback is null, then the button will be disabled.

See also:

- [enabled], which is true if the button is enabled.

### overflowAxis

The direction in which the menu item expands.

If the menu item button is a descendent of [MenuAnchor] or [MenuBar], then this property is ignored.

If [overflowAxis] is [Axis.vertical], the menu will be expanded vertically. If [overflowAxis] is [Axis.horizontal], then the menu will be expanded horizontally.

Defaults to [Axis.horizontal].

### requestFocusOnHover

Determine if hovering can request focus.

Defaults to true.

### semanticsLabel

An optional Semantics label, applied to the entire [MenuItemButton].

A screen reader will default to reading the derived text on the [MenuItemButton] itself, which is not guaranteed to be readable. (For some shortcuts, such as comma, semicolon, and other punctuation, screen readers read silence).

Setting this label overwrites the semantics properties of the entire Widget, including its children. Consider wrapping this widget in [Semantics] if you want to customize other properties besides just the label.

Null by default.

### shortcut

The optional shortcut that selects this [MenuItemButton].

{@macro flutter.material.MenuBar.shortcuts_note}

### statesController

{@macro flutter.material.inkwell.statesController}

### style

Customizes this button's appearance.

Non-null properties of this style override the corresponding properties in [themeStyleOf] and [defaultStyleOf]. [WidgetStateProperty]s that resolve to non-null values will similarly override the corresponding [WidgetStateProperty]s in [themeStyleOf] and [defaultStyleOf].

Null by default.

### trailingIcon

An optional icon to display after the [child] label.

## 实例方法

### defaultStyleOf

```dart
ButtonStyle defaultStyleOf(BuildContext context)
```

Defines the button's default appearance.

{@macro flutter.material.text_button.default_style_of}

{@macro flutter.material.text_button.material3_defaults}

### themeStyleOf

```dart
ButtonStyle? themeStyleOf(BuildContext context)
```

Returns the [MenuButtonThemeData.style] of the closest [MenuButtonTheme] ancestor.
