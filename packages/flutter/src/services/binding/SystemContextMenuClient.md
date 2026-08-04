---
title: SystemContextMenuClient
slug: SystemContextMenuClient-mixin
---

An interface to receive calls related to the system context menu from the engine.

Currently this is only supported on iOS 16+.

See also:
- [SystemContextMenuController], which uses this to provide a fully featured way to control the system context menu.
- [ServicesBinding.systemContextMenuClient], which can be set to a [SystemContextMenuClient] to register it to receive events, or null to unregister.
- [MediaQuery.maybeSupportsShowingSystemContextMenu], which indicates whether the system context menu is supported.
- [SystemContextMenu], which provides a widget interface for displaying the system context menu.

## 实例方法

### handleCustomContextMenuAction

```dart
void handleCustomContextMenuAction(String actionId)
```

Called when a custom context menu action is triggered.

### handleSystemHide

```dart
void handleSystemHide()
```

Handles the system hiding a context menu.

Called only on the single active instance registered with [ServicesBinding.systemContextMenuClient].

