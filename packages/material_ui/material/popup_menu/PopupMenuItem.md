---
title: PopupMenuItem
slug: PopupMenuItem-class
---

An item in a Material Design popup menu.

To show a popup menu, use the [showMenu] function. To create a button that shows a popup menu, consider using [PopupMenuButton].

To show a checkmark next to a popup menu item, consider using [CheckedPopupMenuItem].

Typically the [child] of a [PopupMenuItem] is a [Text] widget. More elaborate menus with icons can use a [ListTile]. By default, a [PopupMenuItem] is [kMinInteractiveDimension] pixels high. If you use a widget with a different height, it must be specified in the [height] property.

{@tool snippet}

Here, a [Text] widget is used with a popup menu item. The `Menu` type is an enum, not shown here.

```dart
const PopupMenuItem<Menu>(
  value: Menu.itemOne,
  child: Text('Item 1'),
)
```

{@end-tool}

See the example at [PopupMenuButton] for how this example could be used in a complete menu, and see the example at [CheckedPopupMenuItem] for one way to keep the text of [PopupMenuItem]s that use [Text] widgets in their [child] slot aligned with the text of [CheckedPopupMenuItem]s or of [PopupMenuItem] that use a [ListTile] in their [child] slot.

See also:

- [PopupMenuDivider], which can be used to divide items from each other.
- [CheckedPopupMenuItem], a variant of [PopupMenuItem] with a checkmark.
- [showMenu], a method to dynamically show a popup menu at a given location.
- [PopupMenuButton], an [IconButton] that automatically shows a menu when it is tapped.

## 构造函数

### new

```dart
const PopupMenuItem({
  Key? key,
  T? value,
  VoidCallback? onTap,
  bool enabled = true,
  double height = kMinInteractiveDimension,
  EdgeInsets? padding,
  TextStyle? textStyle,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  MouseCursor? mouseCursor,
  required Widget? child,
})
```

Creates an item for a popup menu.

By default, the item is [enabled].

## 实例属性

### child

The widget below this widget in the tree.

Typically a single-line [ListTile] (for menus with icons) or a [Text]. An appropriate [DefaultTextStyle] is put in scope for the child. In either case, the text should be short enough that it won't wrap.

### enabled

Whether the user is permitted to select this item.

Defaults to true. If this is false, then the item will not react to touches.

### height

override
The minimum height of the menu item.

Defaults to [kMinInteractiveDimension] pixels.

### labelTextStyle

The label style of the popup menu item.

When [ThemeData.useMaterial3] is true, this styles the text of the popup menu item.

If this property is null, then [PopupMenuThemeData.labelTextStyle] is used. If [PopupMenuThemeData.labelTextStyle] is also null, then [TextTheme.labelLarge] is used with the [ColorScheme.onSurface] color when popup menu item is enabled and the [ColorScheme.onSurface] color with 0.38 opacity when the popup menu item is disabled.

### mouseCursor

{@template flutter.material.popupmenu.mouseCursor}
The cursor for a mouse pointer when it enters or is hovering over the widget.

If [mouseCursor] is a [WidgetStateMouseCursor], [WidgetStateProperty.resolve] is used for the following [WidgetState]s:

- [WidgetState.hovered].
- [WidgetState.focused].
- [WidgetState.disabled].
  {@endtemplate}

If null, then the value of [PopupMenuThemeData.mouseCursor] is used. If that is also null, then [WidgetStateMouseCursor.adaptiveClickable] is used.

### onTap

Called when the menu item is tapped.

### padding

The padding of the menu item.

The [height] property may interact with the applied padding. For example, If a [height] greater than the height of the sum of the padding and [child] is provided, then the padding's effect will not be visible.

If this is null and [ThemeData.useMaterial3] is true, the horizontal padding defaults to 12.0 on both sides.

If this is null and [ThemeData.useMaterial3] is false, the horizontal padding defaults to 16.0 on both sides.

### textStyle

The text style of the popup menu item.

If this property is null, then [PopupMenuThemeData.textStyle] is used. If [PopupMenuThemeData.textStyle] is also null, then [TextTheme.titleMedium] of [ThemeData.textTheme] is used.

### value

The value that will be returned by [showMenu] if this entry is selected.
