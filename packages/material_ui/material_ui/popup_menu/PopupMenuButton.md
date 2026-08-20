---
title: PopupMenuButton
slug: PopupMenuButton-class
---

Displays a menu when pressed and calls [onSelected] when the menu is dismissed because an item was selected. The value passed to [onSelected] is the value of the selected menu item.

One of [child] or [icon] may be provided, but not both. If [icon] is provided, then [PopupMenuButton] behaves like an [IconButton].

If both are null, then a standard overflow icon is created (depending on the platform).

## Updating to [MenuAnchor]

There is a Material 3 component, [MenuAnchor] that is preferred for applications that are configured for Material 3 (see [ThemeData.useMaterial3]). The [MenuAnchor] widget's visuals are a little bit different, see the Material 3 spec at <https://m3.material.io/components/menus/guidelines> for more details.

The [MenuAnchor] widget's API is also slightly different. [MenuAnchor]'s were built to be lower level interface for creating menus that are displayed from an anchor.

There are a few steps you would take to migrate from [PopupMenuButton] to [MenuAnchor]:

1. Instead of using the [PopupMenuButton.itemBuilder] to build a list of [PopupMenuEntry]s, you would use the [MenuAnchor.menuChildren] which takes a list of [Widget]s. Usually, you would use a list of [MenuItemButton]s as shown in the example below.

2. Instead of using the [PopupMenuButton.onSelected] callback, you would set individual callbacks for each of the [MenuItemButton]s using the [MenuItemButton.onPressed] property.

3. To anchor the [MenuAnchor] to a widget, you would use the [MenuAnchor.builder] to return the widget of choice - usually a [TextButton] or an [IconButton].

4. You may want to style the [MenuItemButton]s, see the [MenuItemButton] documentation for details.

Use the sample below for an example of migrating from [PopupMenuButton] to [MenuAnchor].

<callout-box>

This example shows a menu with three items, selecting between an enum's values and setting a `selectedMenu` field based on the selection.

{@macro material_ui.dartpad_guide}

{@example /example/lib/popup_menu/popup_menu.0.dart#body}

</callout-box>

<callout-box>

This example shows how to migrate the above to a [MenuAnchor].

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/menu_anchor.2.dart#body}

</callout-box>

<callout-box>

This sample shows the creation of a popup menu, as described in: https://m3.material.io/components/menus/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/popup_menu/popup_menu.1.dart#body}

</callout-box>

<callout-box>

This sample showcases how to override the [PopupMenuButton] animation curves and duration using [AnimationStyle].

{@macro material_ui.dartpad_guide}

{@example /example/lib/popup_menu/popup_menu.2.dart#body}

</callout-box>

See also:

- [PopupMenuItem], a popup menu entry for a single value.
- [PopupMenuDivider], a popup menu entry that is just a horizontal line.
- [CheckedPopupMenuItem], a popup menu item with a checkmark.
- [showMenu], a method to dynamically show a popup menu at a given location.

## 构造函数

### new

```dart
const PopupMenuButton({
  super.key,
  required PopupMenuItemBuilder<T> itemBuilder,
  T? initialValue,
  VoidCallback? onOpened,
  PopupMenuItemSelected<T>? onSelected,
  PopupMenuCanceled? onCanceled,
  String? tooltip,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  EdgeInsetsGeometry padding = const EdgeInsets.all(8.0),
  EdgeInsetsGeometry? menuPadding,
  Widget? child,
  BorderRadius? borderRadius,
  double? splashRadius,
  Widget? icon,
  double? iconSize,
  Offset offset = Offset.zero,
  bool enabled = true,
  ShapeBorder? shape,
  Color? color,
  Color? iconColor,
  bool? enableFeedback,
  BoxConstraints? constraints,
  PopupMenuPosition? position,
  Clip clipBehavior = Clip.none,
  bool useRootNavigator = false,
  AnimationStyle? popUpAnimationStyle,
  RouteSettings? routeSettings,
  ButtonStyle? style,
  bool? requestFocus,
})
```

Creates a button that shows a popup menu.

## 实例属性

### borderRadius

The border radius for the [InkWell] that wraps the [child].

Defaults to null, which indicates no border radius should be applied.

### child

If provided, [child] is the widget used for this button and the button will utilize an [InkWell] for taps.

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

The [clipBehavior] argument is used the clip shape of the menu.

Defaults to [Clip.none].

### color

If provided, the background color used for the menu.

If this property is null, then [PopupMenuThemeData.color] is used. If [PopupMenuThemeData.color] is also null, then [ThemeData.cardColor] is used in Material 2. In Material3, defaults to [ColorScheme.surfaceContainer].

### constraints

Optional size constraints for the menu.

When unspecified, defaults to:

```dart
const BoxConstraints(
  minWidth: 2.0 * 56.0,
  maxWidth: 5.0 * 56.0,
)
```

The default constraints ensure that the menu width matches maximum width recommended by the Material Design guidelines. Specifying this parameter enables creation of menu wider than the default maximum width.

### elevation

The z-coordinate at which to place the menu when open. This controls the size of the shadow below the menu.

Defaults to 8, the appropriate elevation for popup menus.

### enableFeedback

Whether detected gestures should provide acoustic and/or haptic feedback.

For example, on Android a tap will produce a clicking sound and a long-press will produce a short vibration, when feedback is enabled.

See also:

- [Feedback] for providing platform-specific feedback to certain actions.

### enabled

Whether this popup menu button is interactive.

Defaults to true.

If true, the button will respond to presses by displaying the menu.

If false, the button is styled with the disabled color from the current [Theme] and will not respond to presses or show the popup menu and [onSelected], [onCanceled] and [itemBuilder] will not be called.

This can be useful in situations where the app needs to show the button, but doesn't currently have anything to show in the menu.

### icon

If provided, the [icon] is used for this button and the button will behave like an [IconButton].

### iconColor

If provided, this color is used for the button icon.

If this property is null, then [PopupMenuThemeData.iconColor] is used. If [PopupMenuThemeData.iconColor] is also null then defaults to [IconThemeData.color].

### iconSize

If provided, the size of the [Icon].

If this property is null, then [IconThemeData.size] is used. If [IconThemeData.size] is also null, then default size is 24.0 pixels.

### initialValue

The value of the menu item, if any, that should be highlighted when the menu opens.

### itemBuilder

Called when the button is pressed to create the items to show in the menu.

### menuPadding

If provided, menu padding is used for empty space around the outside of the popup menu.

If this property is null, then [PopupMenuThemeData.menuPadding] is used. If [PopupMenuThemeData.menuPadding] is also null, then vertical padding of 8 pixels is used.

### offset

The offset is applied relative to the initial position set by the [position].

When not set, the offset defaults to [Offset.zero].

### onCanceled

Called when the user dismisses the popup menu without selecting an item.

If the user selects a value, [onSelected] is called instead.

### onOpened

Called when the popup menu is shown.

### onSelected

Called when the user selects a value from the popup menu created by this button.

If the popup menu is dismissed without selecting a value, [onCanceled] is called instead.

### padding

Matches IconButton's 8 dps padding by default. In some cases, notably where this button appears as the trailing element of a list item, it's useful to be able to set the padding to zero.

### popUpAnimationStyle

Used to override the default animation curves and durations of the popup menu's open and close transitions.

If [AnimationStyle.curve] is provided, it will be used to override the default popup animation curve. Otherwise, defaults to [Curves.linear].

If [AnimationStyle.reverseCurve] is provided, it will be used to override the default popup animation reverse curve. Otherwise, defaults to `Interval(0.0, 2.0 / 3.0)`.

If [AnimationStyle.duration] is provided, it will be used to override the default popup animation duration. Otherwise, defaults to 300ms.

To disable the theme animation, use [AnimationStyle.noAnimation].

If this is null, then the default animation will be used.

### position

Whether the popup menu is positioned over or under the popup menu button.

[offset] is used to change the position of the popup menu relative to the position set by this parameter.

If this property is `null`, then [PopupMenuThemeData.position] is used. If [PopupMenuThemeData.position] is also `null`, then the position defaults to [PopupMenuPosition.over] which makes the popup menu appear directly over the button that was used to create it.

### requestFocus

Whether to request focus when the menu appears.

If null, [Navigator.requestFocus] will be used instead.

### routeSettings

Optional route settings for the menu.

See [RouteSettings] for details.

### shadowColor

The color used to paint the shadow below the menu.

If null then the ambient [PopupMenuThemeData.shadowColor] is used. If that is null too, then the overall theme's [ThemeData.shadowColor] (default black) is used.

### shape

If provided, the shape used for the menu.

If this property is null, then [PopupMenuThemeData.shape] is used. If [PopupMenuThemeData.shape] is also null, then the default shape for [MaterialType.card] is used. This default shape is a rectangle with rounded edges of BorderRadius.circular(2.0).

### splashRadius

The splash radius.

If null, default splash radius of [InkWell] or [IconButton] is used.

### style

Customizes this icon button's appearance.

The [style] is only used for Material 3 [IconButton]s. If [ThemeData.useMaterial3] is set to true, [style] is preferred for icon button customization, and any parameters defined in [style] will override the same parameters in [IconButton].

Null by default.

### surfaceTintColor

The color used as an overlay on [color] to indicate elevation.

This is not recommended for use. [Material 3 spec](https://m3.material.io/styles/color/the-color-system/color-roles) introduced a set of tone-based surfaces and surface containers in its [ColorScheme], which provide more flexibility. The intention is to eventually remove surface tint color from the framework.

If null, [PopupMenuThemeData.surfaceTintColor] is used. If that is also null, the default value is [Colors.transparent].

See [Material.surfaceTintColor] for more details on how this overlay is applied.

### tooltip

Text that describes the action that will occur when the button is pressed.

This text is displayed when the user long-presses on the button and is used for accessibility.

### useRootNavigator

Used to determine whether to push the menu to the [Navigator] furthest from or nearest to the given `context`.

Defaults to false.
