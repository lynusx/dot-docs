---
title: TextSelectionToolbarTextButton
slug: TextSelectionToolbarTextButton-class
---

A button styled like a Material native Android text selection menu button.

## 构造函数

### new

```dart
const TextSelectionToolbarTextButton({
  Key? key,
  required Widget child,
  required EdgeInsetsGeometry padding,
  VoidCallback? onPressed,
  AlignmentGeometry? alignment,
})
```

Creates an instance of TextSelectionToolbarTextButton.

## 静态方法

### getPadding

```dart
EdgeInsetsGeometry getPadding(int index, int total)
```

Returns the standard padding for a button at index out of a total number of buttons.

Standard Material [TextSelectionToolbar]s have buttons with different padding depending on their position in the toolbar.

## 实例属性

### alignment

The alignment of the button's child.

By default, this will be [Alignment.center].

See also:

- [ButtonStyle.alignment], which is where this alignment is applied.

### child

{@template flutter.material.TextSelectionToolbarTextButton.child}
The child of this button.

Usually a [Text].
{@endtemplate}

### onPressed

{@template flutter.material.TextSelectionToolbarTextButton.onPressed}
Called when this button is pressed.
{@endtemplate}

### padding

The padding between the button's edge and its child.

In a standard Material [TextSelectionToolbar], the padding depends on the button's position within the toolbar.

See also:

- [getPadding], which calculates the standard padding based on the button's position.
- [ButtonStyle.padding], which is where this padding is applied.

## 实例方法

### copyWith

```dart
TextSelectionToolbarTextButton copyWith({
  Widget? child,
  VoidCallback? onPressed,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
})
```

Returns a copy of the current [TextSelectionToolbarTextButton] instance with specific overrides.
