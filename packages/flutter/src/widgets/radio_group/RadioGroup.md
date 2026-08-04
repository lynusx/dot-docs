---
title: RadioGroup
slug: RadioGroup-class
---

A group for radios.

This widget treats all radios, such as [RawRadio], [Radio], [CupertinoRadio] in the sub tree with the same type T as a group. Radios with different types are not included in the group.

This widget handles the group value for the radios in the subtree with the same value type.

Using this widget also provides keyboard navigation and semantics for the radio buttons that matches [APG](https://www.w3.org/WAI/ARIA/apg/patterns/radio/).

The keyboard behaviors are:
- Tab and Shift+Tab: moves focus into and out of radio group. When focus moves into a radio group and a radio button is select, focus is set on selected button. Otherwise, it focus the first radio button in reading order.
- Space: toggle the selection on the focused radio button.
- Right and down arrow key: move selection to next radio button in the group in reading order.
- Left and up arrow key: move selection to previous radio button in the group in reading order.

Arrow keys will wrap around if it reach the first or last radio in the group.

{@tool dartpad}
Here is an example of RadioGroup widget.

Try using tab, arrow keys, and space to see how the widget responds.

** See code in examples/api/lib/widgets/radio_group/radio_group.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const RadioGroup({
  Key? key,
  T? groupValue,
  required ValueChanged<T?> onChanged,
  required Widget child,
})
```

Creates a radio group.

The `groupValue` set the selection on a subtree radio with the same [RawRadio.value].

The `onChanged` is called when the selection has changed in the subtree radios.

## 静态方法

### maybeOf

```dart
RadioGroupRegistry<T>? maybeOf(BuildContext context)
```

Gets the [RadioGroupRegistry] from the above the context.

This registers a dependencies on the context that it causes rebuild if [RadioGroupRegistry] has changed or its [RadioGroupRegistry.groupValue] has changed.

## 实例属性

### child
{@macro flutter.widgets.ProxyWidget.child}

### groupValue
The selected value under this radio group.

[RawRadio] under this radio group where its [RawRadio.value] equals to this value will be selected.

### onChanged
Called when selection has changed.

The value can be null when unselect the [RawRadio] with [RawRadio.toggleable] set to true.

