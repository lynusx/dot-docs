---
title: CupertinoContextMenuAction
slug: CupertinoContextMenuAction-class
---

A button in a _ContextMenuSheet.

A typical use case is to pass a [Text] as the [child] here, but be sure to use [TextOverflow.ellipsis] for the [Text.overflow] field if the text may be long, as without it the text will wrap to the next line.

## 构造函数

### new

```dart
const CupertinoContextMenuAction({
  super.key,
  required Widget child,
  bool isDefaultAction = false,
  bool isDestructiveAction = false,
  VoidCallback? onPressed,
  IconData? trailingIcon,
})
```

Construct a CupertinoContextMenuAction.

## 实例属性

### child

The widget that will be placed inside the action.

### isDefaultAction

Indicates whether this action should receive the style of an emphasized, default action.

### isDestructiveAction

Indicates whether this action should receive the style of a destructive action.

### onPressed

Called when the action is pressed.

### trailingIcon

An optional icon to display to the right of the child.

Will be colored in the same way as the [TextStyle] used for [child] (for example, if using [isDestructiveAction]).
