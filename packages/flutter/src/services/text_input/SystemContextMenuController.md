---
title: SystemContextMenuController
slug: SystemContextMenuController-class
---

Allows access to the system context menu.

The context menu is the menu that appears, for example, when doing text selection. Flutter typically draws this menu itself, but this class deals with the platform-rendered context menu.

Only one instance can be visible at a time. Calling [show] while the system context menu is already visible will hide it and show it again at the new [Rect]. An instance that is hidden is informed via [onSystemHide].

Currently this system context menu is bound to text input. The buttons that are shown and the actions they perform are dependent on the currently active [TextInputConnection]. Using this without an active [TextInputConnection] is a noop.

Call [dispose] when no longer needed.

See also:

- [ContextMenuController], which controls Flutter-drawn context menus.
- [SystemContextMenu], which wraps this functionality in a widget.
- [MediaQuery.maybeSupportsShowingSystemContextMenu], which indicates whether the system context menu is supported.

## 构造函数

### new

```dart
SystemContextMenuController({VoidCallback? onSystemHide})
```

Creates an instance of [SystemContextMenuController].

Not shown until [show] is called.

## 实例属性

### isVisible
no setter
Indicates whether the system context menu managed by this controller is currently being displayed to the user.

### onSystemHide
Called when the system has hidden the context menu.

For example, tapping outside of the context menu typically causes the system to hide it directly. Flutter is made aware that the context menu is no longer visible through this callback.

This is not called when [show]ing a new system context menu causes another to be hidden.

## 实例方法

### dispose

```dart
void dispose()
```

Used to release resources when this instance will never be used again.

### hide

```dart
Future<void> hide()
```

Hides this system context menu.

If this hasn't been shown, or if another instance has hidden this menu, does nothing.

Currently this is only supported on iOS 16.0 and later.

See also:

- [show], which shows the menu hidden by this method.
- [MediaQuery.supportsShowingSystemContextMenu], which indicates whether the system context menu is supported on the current platform.

### show

```dart
Future<void> show(Rect targetRect)
```

Shows the system context menu anchored on the given [Rect].

Currently only supported on iOS 16.0 and later. Check [MediaQuery.maybeSupportsShowingSystemContextMenu] before calling this.

The [Rect] represents what the context menu is pointing to. For example, for some text selection, this would be the selection [Rect].

Currently this system context menu is bound to text input. Using this without an active [TextInputConnection] will be a noop.

There can only be one system context menu visible at a time. Calling this while another system context menu is already visible will remove the old menu before showing the new menu.

See also:

- [hide], which hides the menu shown by this method.
- [MediaQuery.supportsShowingSystemContextMenu], which indicates whether this method is supported on the current platform.

### showWithItems

```dart
Future<void> showWithItems(
  Rect targetRect,
  List<IOSSystemContextMenuItemData> items,
)
```

Shows the system context menu anchored on the given [Rect] with the given buttons.

Currently only supported on iOS 16.0 and later. Check [MediaQuery.maybeSupportsShowingSystemContextMenu] before calling this.

The [Rect] represents what the context menu is pointing to. For example, for some text selection, this would be the selection [Rect].

`items` specifies the buttons that appear in the menu. The buttons that appear in the menu will be exactly as given and will not automatically update based on the state of the input field. See [SystemContextMenu.getDefaultItems] for the default items for a given [EditableTextState].

Currently this system context menu is bound to text input. Using this without an active [TextInputConnection] will be a noop.

There can only be one system context menu visible at a time. Calling this while another system context menu is already visible will remove the old menu before showing the new menu.

See also:

- [hide], which hides the menu shown by this method.
- [MediaQuery.supportsShowingSystemContextMenu], which indicates whether this method is supported on the current platform.

