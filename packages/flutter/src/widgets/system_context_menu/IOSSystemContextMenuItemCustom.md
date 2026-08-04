---
title: IOSSystemContextMenuItemCustom
slug: IOSSystemContextMenuItemCustom-class
---

Creates an instance of [IOSSystemContextMenuItem] for custom action buttons defined by the developer.

Only supported on iOS 16.0 and above.

The [title] and [onPressed] callback must be provided.

{@tool dartpad}
This example shows how to add custom menu items to the iOS system context menu.

** See code in examples/api/lib/widgets/system_context_menu/system_context_menu.1.dart **
{@end-tool}

See also:

- [SystemContextMenu], a widget that can be used to display the system context menu.
- [IOSSystemContextMenuItemDataCustom], which specifies the data to be sent to the platform for this button.

## 构造函数

### new

```dart
const IOSSystemContextMenuItemCustom({
  required String title,
  required VoidCallback onPressed,
})
```

Creates an instance of [IOSSystemContextMenuItemCustom].

## 实例属性

### onPressed
The callback that is called when the button is pressed.

