---
title: Chip
slug: Chip-class
---

A Material Design chip.

Chips are compact elements that represent an attribute, text, entity, or action.

Supplying a non-null [onDeleted] callback will cause the chip to include a button for deleting the chip.

Its ancestors must include [Material], [MediaQuery], [Directionality], and [MaterialLocalizations]. Typically all of these widgets are provided by [MaterialApp] and [Scaffold]. The [label] and [clipBehavior] arguments must not be null.

<callout-box>

```dart
Chip(
  avatar: CircleAvatar(
    backgroundColor: Colors.grey.shade800,
    child: const Text('AB'),
  ),
  label: const Text('Aaron Burr'),
)
```

</callout-box>

See also:

- [InputChip], a chip that represents a complex piece of information, such as an entity (person, place, or thing) or conversational text, in a compact form.
- [ChoiceChip], allows a single selection from a set of options. Choice chips contain related descriptive text or categories.
- [FilterChip], uses tags or descriptive words as a way to filter content.
- [ActionChip], represents an action related to primary content.
- [CircleAvatar], which shows images or initials of entities.
- [Wrap], A widget that displays its children in multiple horizontal or vertical runs.
- <https://material.io/design/components/chips.html>

## 构造函数

### new

```dart
const Chip({
  super.key,
  Widget? avatar,
  required Widget label,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? labelPadding,
  Widget? deleteIcon,
  VoidCallback? onDeleted,
  Color? deleteIconColor,
  String? deleteButtonTooltipMessage,
  BorderSide? side,
  OutlinedBorder? shape,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  WidgetStateProperty<Color?>? color,
  Color? backgroundColor,
  EdgeInsetsGeometry? padding,
  VisualDensity? visualDensity,
  MaterialTapTargetSize? materialTapTargetSize,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  IconThemeData? iconTheme,
  BoxConstraints? avatarBoxConstraints,
  BoxConstraints? deleteIconBoxConstraints,
  ChipAnimationStyle? chipAnimationStyle,
  MouseCursor? mouseCursor,
})
```

Creates a Material Design chip.

The [elevation] must be null or non-negative.
