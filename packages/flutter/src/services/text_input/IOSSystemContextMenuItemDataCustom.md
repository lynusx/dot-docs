---
title: IOSSystemContextMenuItemDataCustom
slug: IOSSystemContextMenuItemDataCustom-class
---

An [IOSSystemContextMenuItemData] for custom action buttons defined by the developer.

Must specify a [title] and [onPressed].

Only supported on iOS 16.0 and above.

See also:

- [SystemContextMenuController], which is used to show the system context menu.
- [IOSSystemContextMenuItemCustom], which performs a similar role but at the widget level.

## 构造函数

### new

```dart
const IOSSystemContextMenuItemDataCustom({
  required String title,
  required VoidCallback onPressed,
})
```

Creates an instance of [IOSSystemContextMenuItemDataCustom].

## 实例属性

### callbackId
no setter
The unique identifier for this custom action.

### onPressed
The callback to be executed when the item is selected.

