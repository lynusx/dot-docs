---
title: ContextMenuButtonItem
slug: ContextMenuButtonItem-class
---

The type and callback for a context menu button.

See also:

- [AdaptiveTextSelectionToolbar], which can take a list of ContextMenuButtonItems and create a platform-specific context menu with the indicated buttons.
- [IOSSystemContextMenuItem], which serves a similar role but for system-drawn context menu items on iOS.

## 构造函数

### new

```dart
const ContextMenuButtonItem({
  required VoidCallback? onPressed,
  ContextMenuButtonType type = ContextMenuButtonType.custom,
  String? label,
})
```

Creates a const instance of [ContextMenuButtonItem].

## 实例属性

### label
The label to display on the button.

If a [type] other than [ContextMenuButtonType.custom] is given and a label is not provided, then the default label for that type for the platform will be looked up.

### onPressed
The callback to be called when the button is pressed.

### type
The type of button this represents.

## 实例方法

### copyWith

```dart
ContextMenuButtonItem copyWith({
  VoidCallback? onPressed,
  ContextMenuButtonType? type,
  String? label,
})
```

Creates a new [ContextMenuButtonItem] with the provided parameters overridden.

