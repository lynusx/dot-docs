---
title: SimpleDialogOption
slug: SimpleDialogOption-class
---

An option used in a [SimpleDialog].

A simple dialog offers the user a choice between several options. This widget is commonly used to represent each of the options. If the user selects this option, the widget will call the [onPressed] callback, which typically uses [Navigator.pop] to close the dialog.

The padding on a [SimpleDialogOption] is configured to combine with the default [SimpleDialog.contentPadding] so that each option ends up 8 pixels from the other vertically, with 20 pixels of spacing between the dialog's title and the first option, and 24 pixels of spacing between the last option and the bottom of the dialog.

<callout-box>

```dart
SimpleDialogOption(
  onPressed: () { Navigator.pop(context, Department.treasury); },
  child: const Text('Treasury department'),
)
```

</callout-box>

See also:

- [SimpleDialog], for a dialog in which to use this widget.
- [showDialog], which actually displays the dialog and returns its result.
- [TextButton], which are commonly used as actions in other kinds of dialogs, such as [AlertDialog]s.
- <https://material.io/design/components/dialogs.html#simple-dialog>

## 构造函数

### new

```dart
const SimpleDialogOption({
  super.key,
  VoidCallback? onPressed,
  EdgeInsets? padding,
  Widget? child,
})
```

Creates an option for a [SimpleDialog].

## 实例属性

### child

The widget below this widget in the tree.

Typically a [Text] widget.

### onPressed

The callback that is called when this option is selected.

If this is set to null, the option cannot be selected.

When used in a [SimpleDialog], this will typically call [Navigator.pop] with a value for [showDialog] to complete its future with.

### padding

The amount of space to surround the [child] with.

Defaults to EdgeInsets.symmetric(vertical: 8.0, horizontal: 24.0).
