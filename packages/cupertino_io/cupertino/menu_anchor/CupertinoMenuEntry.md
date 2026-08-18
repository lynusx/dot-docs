---
title: CupertinoMenuEntry
slug: CupertinoMenuEntry-class
---

Implement [CupertinoMenuEntry] to define how a menu item should be drawn in a menu.

## 实例属性

### isDivider

no setter
Whether this menu item is a divider.

When true, a divider will not be drawn above or below this menu item. Otherwise, adjacent menu items will be separated by a divider.

## 实例方法

### hasLeading

```dart
bool hasLeading(BuildContext context)
```

Whether this menu item has a leading widget.

If [hasLeading] returns true, siblings of this menu item that are missing a leading widget will have leading space added to align the leading edges of all menu items.
