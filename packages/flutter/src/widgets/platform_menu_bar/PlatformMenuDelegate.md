---
title: PlatformMenuDelegate
slug: PlatformMenuDelegate-class
---

An abstract delegate class that can be used to set [WidgetsBinding.platformMenuDelegate] to provide for managing platform menus.

This can be subclassed to provide a different menu plugin than the default system-provided plugin for managing [PlatformMenuBar] menus.

The [setMenus] method allows for setting of the menu hierarchy when the [PlatformMenuBar] menu hierarchy changes.

This delegate doesn't handle the results of clicking on a menu item, which is left to the implementor of subclasses of [PlatformMenuDelegate] to handle for their implementation.

This delegate typically knows how to serialize a [PlatformMenu] hierarchy, send it over a channel, and register for calls from the channel when a menu is invoked or a submenu is opened or closed.

See [DefaultPlatformMenuDelegate] for an example of implementing one of these.

See also:

- [PlatformMenuBar], the widget that adds a platform menu bar to an application, and uses [setMenus] to send the menus to the platform.
- [PlatformMenu], the class that describes a menu item with children that appear in a cascading menu.
- [PlatformMenuItem], the class that describes the leaves of a menu hierarchy.

## 构造函数

### new

```dart
const PlatformMenuDelegate()
```

A const constructor so that subclasses can have const constructors.

## 实例方法

### clearMenus

```dart
void clearMenus()
```

Clears any existing platform-rendered menus and leaves the application with no menus.

It is not necessary to call this before updating the menu with [setMenus].

### debugLockDelegate

```dart
bool debugLockDelegate(BuildContext context)
```

This is called by [PlatformMenuBar] when it is initialized, to be sure that only one is active at a time.

The [debugLockDelegate] function should be called before the first call to [setMenus].

If the lock is successfully acquired, [debugLockDelegate] will return true.

If your implementation of a [PlatformMenuDelegate] can have only limited active instances, enforce it when you override this function.

See also:

- [debugUnlockDelegate], where the delegate is unlocked.

### debugUnlockDelegate

```dart
bool debugUnlockDelegate(BuildContext context)
```

This is called by [PlatformMenuBar] when it is disposed, so that another one can take over.

If the [debugUnlockDelegate] successfully unlocks the delegate, it will return true.

See also:

- [debugLockDelegate], where the delegate is locked.

### setMenus

```dart
void setMenus(List<PlatformMenuItem> topLevelMenus)
```

Sets the entire menu hierarchy for a platform-rendered menu bar.

The `topLevelMenus` argument is the list of menus that appear in the menu bar, which themselves can have children.

To update the menu hierarchy or menu item state, call [setMenus] with the modified hierarchy, and it will overwrite the previous menu state.

See also:

- [PlatformMenuBar], the widget that adds a platform menu bar to an application.
- [PlatformMenu], the class that describes a menu item with children that appear in a cascading menu.
- [PlatformMenuItem], the class that describes the leaves of a menu hierarchy.

