---
title: DropdownMenuEntry
slug: DropdownMenuEntry-class
---

Defines a [DropdownMenu] menu button that represents one item view in the menu.

See also:

- [DropdownMenu]

## 构造函数

### new

```dart
const DropdownMenuEntry({
  required T value,
  required String label,
  Widget? labelWidget,
  Widget? leadingIcon,
  Widget? trailingIcon,
  bool enabled = true,
  ButtonStyle? style,
})
```

Creates an entry that is used with [DropdownMenu.dropdownMenuEntries].

## 实例属性

### enabled

Whether the menu item is enabled or disabled.

The default value is true. If true, the [DropdownMenuEntry.label] will be filled out in the text field of the [DropdownMenu] when this entry is clicked; otherwise, this entry is disabled.

### label

The label displayed in the center of the menu item.

### labelWidget

Overrides the default label widget which is `Text(label)`.

This widget is only displayed in the open dropdown menu. When an item is selected, the menu closes and the text field displays the plain text of the [label].

The dropdown menu's closed state is a text field or a read-only text field on mobile, which can only display text. While custom widgets like icons or images can be shown in [labelWidget] when the menu is open, the text field will only show the [label] string upon selection.

To control the text that appears in the text field for a selected item, set the [label] property to a descriptive string.

<callout-box>

This sample shows how to override the default label [Text] widget with one that forces the menu entry to appear on one line by specifying [Text.maxLines] and [Text.overflow].

{@macro material_ui.dartpad_guide}

{@example /example/lib/dropdown_menu/dropdown_menu_entry_label_widget.0.dart#body}

</callout-box>

### leadingIcon

An optional icon to display before the label.

### style

Customizes this menu item's appearance.

Null by default.

### trailingIcon

An optional icon to display after the label.

### value

the value used to identify the entry.

This value must be unique across all entries in a [DropdownMenu].
