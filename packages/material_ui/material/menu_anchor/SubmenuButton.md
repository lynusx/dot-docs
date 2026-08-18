---
title: SubmenuButton
slug: SubmenuButton-class
---

A menu button that displays a cascading menu.

It can be used as part of a [MenuBar], or as a standalone widget.

This widget represents a menu item that has a submenu. Like the leaf [MenuItemButton], it shows a label with an optional leading or trailing icon, but additionally shows an arrow icon showing that it has a submenu.

By default the submenu will appear to the side of the controlling button. The alignment and offset of the submenu can be controlled by setting [MenuStyle.alignment] on the [style] and the [alignmentOffset] argument, respectively.

When activated (by being clicked, through keyboard navigation, or via hovering with a mouse), it will open a submenu containing the [menuChildren].

If [menuChildren] is empty, then this menu item will appear disabled.

See also:

- [MenuItemButton], a widget that represents a leaf menu item that does not host a submenu.
- [MenuBar], a widget that renders menu items in a row in a Material Design style.
- [MenuAnchor], a widget that creates a region with a submenu and shows it when requested.
- [PlatformMenuBar], a widget that renders similar menu bar items from a [PlatformMenuItem] using platform-native APIs instead of Flutter.

## 构造函数

### new

```dart
const SubmenuButton({
  Key? key,
  ValueChanged<bool>? onHover,
  ValueChanged<bool>? onFocusChange,
  VoidCallback? onOpen,
  VoidCallback? onClose,
  MenuController? controller,
  ButtonStyle? style,
  MenuStyle? menuStyle,
  Offset? alignmentOffset,
  Clip clipBehavior = Clip.hardEdge,
  FocusNode? focusNode,
  MaterialStatesController? statesController,
  Widget? leadingIcon,
  Widget? trailingIcon,
  WidgetStateProperty<Widget?>? submenuIcon,
  bool useRootOverlay = false,
  Duration hoverOpenDelay = Duration.zero,
  bool animated = false,
  ValueChanged<AnimationStatus>? onAnimationStatusChanged,
  required List<Widget> menuChildren,
  required Widget? child,
})
```

Creates a const [SubmenuButton].

The [child] and [menuChildren] attributes are required.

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

A static convenience method that constructs a [SubmenuButton]'s [ButtonStyle] given simple values.

The [foregroundColor] color is used to create a [WidgetStateProperty] [ButtonStyle.foregroundColor] value. Specify a value for [foregroundColor] to specify the color of the button's icons. Use [backgroundColor] for the button's background fill color. Use [disabledForegroundColor] and [disabledBackgroundColor] to specify the button's disabled icon and fill color.

Similarly, the [enabledMouseCursor] and [disabledMouseCursor] parameters are used to construct [ButtonStyle.mouseCursor].

The [iconColor], [disabledIconColor] are used to construct [ButtonStyle.iconColor] and [iconSize] is used to construct [ButtonStyle.iconSize].

All of the other parameters are either used directly or used to create a [WidgetStateProperty] with a single value for all states.

All parameters default to null, by default this method returns a [ButtonStyle] that doesn't override anything.

For example, to override the default foreground color for a [SubmenuButton], as well as its overlay color, with all of the standard opacity adjustments for the pressed, focused, and hovered states, one could write:

```dart
SubmenuButton(
  leadingIcon: const Icon(Icons.pets),
  style: SubmenuButton.styleFrom(foregroundColor: Colors.green),
  menuChildren: const <Widget>[ /* ... */ ],
  child: const Text('Button Label'),
),
```

## 实例属性

### alignmentOffset

The offset of the menu relative to the alignment origin determined by [MenuStyle.alignment] on the [style] attribute.

Use this for fine adjustments of the menu placement.

Defaults to an offset that takes into account the padding of the menu so that the top starting corner of the first menu item is aligned with the top of the [MenuAnchor] region.

### animated

Whether the menu should open and close with an animation.

Defaults to false.

### child

The widget displayed in the middle portion of this button.

Typically this is the button's label, using a [Text] widget.

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### controller

An optional [MenuController] for this submenu.

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### hoverOpenDelay

The duration to wait before opening the menu when the button is hovered.

Because [MenuBar] children can only be opened by hover if a sibling [SubmenuButton] is already open, providing a [hoverOpenDelay] to direct children of a [MenuBar] will throw an assertion error. This is to avoid the case where the [hoverOpenDelay] for a [SubmenuButton] is longer than the duration of a sibling's closing animation, which leads to that menu never opening.

Defaults to [Duration.zero].

### leadingIcon

An optional icon to display before the [child].

### menuChildren

The list of widgets that appear in the menu when it is opened.

These can be any widget, but are typically either [MenuItemButton] or [SubmenuButton] widgets.

If [menuChildren] is empty, then the button for this menu item will be disabled.

### menuStyle

The [MenuStyle] of the menu specified by [menuChildren].

Defaults to the value of [MenuThemeData.style] of the ambient [MenuTheme].

### onAnimationStatusChanged

An optional callback that is invoked when the [AnimationStatus] of the menu changes during open and close animations.

If [animated] is false, this callback will only be invoked with [AnimationStatus.completed] when the menu is opened, and [AnimationStatus.dismissed] when the menu is closed.

Because the [MenuController.isOpen] property is true while the menu is opening, opened, and closing, it cannot be used to determine whether the menu is in the process of closing or opening. As such, this callback provides a way to determine when the menu is opening or closing.

Defaults to null.

### onClose

A callback that is invoked when the menu is closed.

### onFocusChange

Handler called when the focus changes.

Called with true if this widget's [focusNode] gains focus, and false if it loses focus.

### onHover

Called when a pointer enters or exits the button response area.

The value passed to the callback is true if a pointer has entered this part of the button and false if a pointer has exited.

### onOpen

A callback that is invoked when the menu is opened.

### statesController

{@macro flutter.material.inkwell.statesController}

### style

Customizes this button's appearance.

Non-null properties of this style override the corresponding properties in [themeStyleOf] and [defaultStyleOf]. [WidgetStateProperty]s that resolve to non-null values will similarly override the corresponding [WidgetStateProperty]s in [themeStyleOf] and [defaultStyleOf].

Null by default.

### submenuIcon

If provided, the widget replaces the default [SubmenuButton] arrow icon.

Resolves in the following states:

- [WidgetState.disabled].
- [WidgetState.hovered].
- [WidgetState.focused].

If this is null, then the value of [MenuThemeData.submenuIcon] is used. If that is also null, then defaults to a right arrow icon with the size of 24 pixels.

### trailingIcon

An optional icon to display after the [child].

### useRootOverlay

{@macro flutter.widgets.RawMenuAnchor.useRootOverlay}

Defaults to false.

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
