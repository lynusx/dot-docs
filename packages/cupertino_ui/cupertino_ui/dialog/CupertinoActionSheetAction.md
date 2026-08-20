---
title: CupertinoActionSheetAction
slug: CupertinoActionSheetAction-class
---

The content of a typical action button in a [CupertinoActionSheet].

This widget draws the content of a button, i.e. the text, while the background of the button is drawn by [CupertinoActionSheet]. When [focusNode] has focus, this widget will draw the background of color [focusColor].

See also:

- [CupertinoActionSheet], an alert that presents the user with a set of two or more choices related to the current context.

## 构造函数

### new

```dart
const CupertinoActionSheetAction({
  super.key,
  required VoidCallback onPressed,
  bool isDefaultAction = false,
  bool isDestructiveAction = false,
  MouseCursor? mouseCursor,
  FocusNode? focusNode,
  Color? focusColor,
  required Widget child,
})
```

Creates an action for an iOS-style action sheet.

## 实例属性

### child

The widget below this widget in the tree.

Typically a [Text] widget.

### focusColor

The color of the background that highlights active focus.

A transparency of [kCupertinoButtonTintedOpacityLight] (light mode) or [kCupertinoButtonTintedOpacityDark] (dark mode) is automatically applied to this color.

When [focusColor] is null, defaults to [CupertinoColors.activeBlue].

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### isDefaultAction

Whether this action is the default choice in the action sheet.

Default buttons have bold text.

### isDestructiveAction

Whether this action might change or delete data.

Destructive buttons have red text.

### mouseCursor

The cursor that will be shown when hovering over the button.

If null, defaults to [SystemMouseCursors.click] on web and [MouseCursor.defer] on other platforms.

### onPressed

The callback that is called when the button is selected.

The button can be selected by either by tapping on this button or by pressing elsewhere and sliding onto this button before releasing.
