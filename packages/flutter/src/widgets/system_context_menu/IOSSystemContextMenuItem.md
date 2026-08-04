---
title: IOSSystemContextMenuItem
slug: IOSSystemContextMenuItem-class
---

Describes a context menu button that will be rendered in the iOS system context menu and not by Flutter itself.

See also:

- [SystemContextMenu], a widget that can be used to display the system context menu.
- [IOSSystemContextMenuItemData], which performs a similar role but at the method channel level and mirrors the requirements of the method channel API.
- [ContextMenuButtonItem], which performs a similar role for Flutter-drawn context menus.

## 实例属性

### title
no setter
The text to display to the user.

Not exposed for some built-in menu items whose title is always set by the platform.

## 实例方法

### getData

```dart
IOSSystemContextMenuItemData getData(
  WidgetsLocalizations localizations,
)
```

Returns the representation of this class used by method channels.

