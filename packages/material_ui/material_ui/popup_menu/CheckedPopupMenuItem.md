---
title: CheckedPopupMenuItem
slug: CheckedPopupMenuItem-class
---

An item with a checkmark in a Material Design popup menu.

To show a popup menu, use the [showMenu] function. To create a button that shows a popup menu, consider using [PopupMenuButton].

A [CheckedPopupMenuItem] is kMinInteractiveDimension pixels high, which matches the default minimum height of a [PopupMenuItem]. The horizontal layout uses [ListTile]; the checkmark is an [Icons.done] icon, shown in the [ListTile.leading] position.

<callout-box>

Suppose a `Commands` enum exists that lists the possible commands from a particular popup menu, including `Commands.heroAndScholar` and `Commands.hurricaneCame`, and further suppose that there is a `_heroAndScholar` member field which is a boolean. The example below shows a menu with one menu item with a checkmark that can toggle the boolean, and one menu item without a checkmark for selecting the second option. (It also shows a divider placed between the two menu items.)

```dart
PopupMenuButton<Commands>(
  onSelected: (Commands result) {
    switch (result) {
      case Commands.heroAndScholar:
        setState(() { _heroAndScholar = !_heroAndScholar; });
      case Commands.hurricaneCame:
        // ...handle hurricane option
        break;
      // ...other items handled here
    }
  },
  itemBuilder: (BuildContext context) => <PopupMenuEntry<Commands>>[
    CheckedPopupMenuItem<Commands>(
      checked: _heroAndScholar,
      value: Commands.heroAndScholar,
      child: const Text('Hero and scholar'),
    ),
    const PopupMenuDivider(),
    const PopupMenuItem<Commands>(
      value: Commands.hurricaneCame,
      child: ListTile(leading: Icon(null), title: Text('Bring hurricane')),
    ),
    // ...other items listed here
  ],
)
```

</callout-box>

In particular, observe how the second menu item uses a [ListTile] with a blank [Icon] in the [ListTile.leading] position to get the same alignment as the item with the checkmark.

See also:

- [PopupMenuItem], a popup menu entry for picking a command (as opposed to toggling a value).
- [PopupMenuDivider], a popup menu entry that is just a horizontal line.
- [showMenu], a method to dynamically show a popup menu at a given location.
- [PopupMenuButton], an [IconButton] that automatically shows a menu when it is tapped.

## 构造函数

### new

```dart
const CheckedPopupMenuItem({
  super.key,
  T? value,
  bool checked = false,
  bool enabled,
  EdgeInsets? padding,
  double height,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  MouseCursor? mouseCursor,
  Widget? child,
  VoidCallback? onTap,
})
```

Creates a popup menu item with a checkmark.

By default, the menu item is [enabled] but unchecked. To mark the item as checked, set [checked] to true.

## 实例属性

### checked

Whether to display a checkmark next to the menu item.

Defaults to false.

When true, an [Icons.done] checkmark is displayed.

When this popup menu item is selected, the checkmark will fade in or out as appropriate to represent the implied new state.

### child

override
no setter
The widget below this widget in the tree.

Typically a [Text]. An appropriate [DefaultTextStyle] is put in scope for the child. The text should be short enough that it won't wrap.

This widget is placed in the [ListTile.title] slot of a [ListTile] whose [ListTile.leading] slot is an [Icons.done] icon.
