---
title: CupertinoDialogAction
slug: CupertinoDialogAction-class
---

A button typically used in a [CupertinoAlertDialog].

See also:

- [CupertinoAlertDialog], a dialog that informs the user about situations that require acknowledgment.

## 构造函数

### new

```dart
const CupertinoDialogAction({
  super.key,
  VoidCallback? onPressed,
  bool isDefaultAction = false,
  bool isDestructiveAction = false,
  TextStyle? textStyle,
  MouseCursor? mouseCursor,
  required Widget child,
})
```

Creates an action for an iOS-style dialog.

## 实例属性

### child

The widget below this widget in the tree.

Typically a [Text] widget.

### isDefaultAction

Set to true if button is the default choice in the dialog.

Default buttons have bold text. Similar to [UIAlertController.preferredAction](https://developer.apple.com/documentation/uikit/uialertcontroller/1620102-preferredaction), but more than one action can have this attribute set to true in the same [CupertinoAlertDialog].

This parameters defaults to false.

### isDestructiveAction

Whether this action destroys an object.

For example, an action that deletes an email is destructive.

Defaults to false.

### mouseCursor

The cursor that will be shown when hovering over the button.

If null, defaults to [SystemMouseCursors.click] on web and [MouseCursor.defer] on other platforms.

### onPressed

The callback that is called when the button is tapped or otherwise activated.

If this is set to null, the button will be disabled.

### textStyle

[TextStyle] to apply to any text that appears in this button.

Dialog actions have a built-in text resizing policy for long text. To ensure that this resizing policy always works as expected, [textStyle] must be used if a text size is desired other than that specified in [_kCupertinoDialogActionStyle].
