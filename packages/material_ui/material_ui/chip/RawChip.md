---
title: RawChip
slug: RawChip-class
---

A raw Material Design chip.

This serves as the basis for all of the chip widget types to aggregate. It is typically not created directly, one of the other chip types that are appropriate for the use case are used instead:

- [Chip] a simple chip that can only display information and be deleted.
- [InputChip] represents a complex piece of information, such as an entity (person, place, or thing) or conversational text, in a compact form.
- [ChoiceChip] allows a single selection from a set of options.
- [FilterChip] a chip that uses tags or descriptive words as a way to filter content.
- [ActionChip]s display a set of actions related to primary content.

Raw chips are typically only used if you want to create your own custom chip type.

Raw chips can be selected by setting [onSelected], deleted by setting [onDeleted], and pushed like a button with [onPressed]. They have a [label], and they can have a leading icon (see [avatar]) and a trailing icon ([deleteIcon]). Colors and padding can be customized.

Requires one of its ancestors to be a [Material] widget.

See also:

- [CircleAvatar], which shows images or initials of people.
- [Wrap], A widget that displays its children in multiple horizontal or vertical runs.
- <https://material.io/design/components/chips.html>

## 构造函数

### new

```dart
const RawChip({
  super.key,
  ChipThemeData? defaultProperties,
  Widget? avatar,
  required Widget label,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? padding,
  VisualDensity? visualDensity,
  EdgeInsetsGeometry? labelPadding,
  Widget? deleteIcon,
  VoidCallback? onDeleted,
  Color? deleteIconColor,
  String? deleteButtonTooltipMessage,
  VoidCallback? onPressed,
  ValueChanged<bool>? onSelected,
  double? pressElevation,
  bool tapEnabled = true,
  bool selected = false,
  bool isEnabled = true,
  Color? disabledColor,
  Color? selectedColor,
  String? tooltip,
  BorderSide? side,
  OutlinedBorder? shape,
  Clip clipBehavior = Clip.none,
  FocusNode? focusNode,
  bool autofocus = false,
  WidgetStateProperty<Color?>? color,
  Color? backgroundColor,
  MaterialTapTargetSize? materialTapTargetSize,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  IconThemeData? iconTheme,
  Color? selectedShadowColor,
  bool? showCheckmark,
  Color? checkmarkColor,
  ShapeBorder avatarBorder = const CircleBorder(),
  BoxConstraints? avatarBoxConstraints,
  BoxConstraints? deleteIconBoxConstraints,
  ChipAnimationStyle? chipAnimationStyle,
  MouseCursor? mouseCursor,
})
```

Creates a RawChip.

The [onPressed] and [onSelected] callbacks must not both be specified at the same time.

The [pressElevation] and [elevation] must be null or non-negative. Typically, [pressElevation] is greater than [elevation].

## 实例属性

### defaultProperties

Defines the defaults for the chip properties if they are not specified elsewhere.

If null then [ChipThemeData.fromDefaults] will be used for the default properties.

### tapEnabled

If set, this indicates that the chip should be disabled if all of the tap callbacks ([onSelected], [onPressed]) are null.

For example, the [Chip] class sets this to false because it can't be disabled, even if no callbacks are set on it, since it is used for displaying information only.

Defaults to true.
