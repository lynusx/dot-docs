---
title: SystemContextMenu
slug: SystemContextMenu-class
---

Displays the system context menu on top of the Flutter view.

Currently, only supports iOS 16.0 and above and displays nothing on other platforms.

The context menu is the menu that appears, for example, when doing text selection. Flutter typically draws this menu itself, but this class deals with the platform-rendered context menu instead.

There can only be one system context menu visible at a time. Building this widget when the system context menu is already visible will hide the old one and display this one. A system context menu that is hidden is informed via [onSystemHide].

Pass [items] to specify the buttons that will appear in the menu. Any items without a title will be given a default title from [WidgetsLocalizations].

By default, [items] will be set to the result of [getDefaultItems]. This method considers the state of the [EditableTextState] so that, for example, it will only include [IOSSystemContextMenuItemCopy] if there is currently a selection to copy.

To check if the current device supports showing the system context menu, call [isSupported].

{@tool dartpad}
This example shows how to create a [TextField] that uses the system context menu where supported and does not show a system notification when the user presses the "Paste" button.

** See code in examples/api/lib/widgets/system_context_menu/system_context_menu.0.dart **
{@end-tool}

See also:

- [SystemContextMenuController], which directly controls the hiding and showing of the system context menu.

## 构造函数

### _

```dart
const SystemContextMenu._({
  Key? key,
  required Rect anchor,
  required List<IOSSystemContextMenuItem> items,
  VoidCallback? onSystemHide,
})
```

Creates an instance of [SystemContextMenu] that points to the given [anchor].

### editableText

```dart
SystemContextMenu.editableText({
  Key? key,
  required EditableTextState editableTextState,
  List<IOSSystemContextMenuItem>? items,
})
```

Creates an instance of [SystemContextMenu] for the field indicated by the given [EditableTextState].

## 静态方法

### getDefaultItems

```dart
List<IOSSystemContextMenuItem> getDefaultItems(
  EditableTextState editableTextState,
)
```

The default [items] for the given [EditableTextState].

For example, [IOSSystemContextMenuItemCopy] will only be included when the field represented by the [EditableTextState] has a selection.

See also:

- [EditableTextState.contextMenuButtonItems], which provides the default [ContextMenuButtonItem]s for the Flutter-rendered context menu.

### isSupported

```dart
bool isSupported(BuildContext context)
```

Whether the current device supports showing the system context menu.

Currently, this is only supported on newer versions of iOS.

See also:

- [isSupportedByField], which uses this method and determines whether an individual [EditableTextState] supports the system context menu.

### isSupportedByField

```dart
bool isSupportedByField(EditableTextState editableTextState)
```

Whether the given field supports showing the system context menu.

Currently [SystemContextMenu] is only supported with an active [TextInputConnection]. In cases where this isn't possible, such as in a read-only field, fall back to using a Flutter-rendered context menu like [AdaptiveTextSelectionToolbar].

See also:

- [isSupported], which is used by this method and determines whether the platform in general supports showing the system context menu.

## 实例属性

### anchor
The [Rect] that the context menu should point to.

### items
A list of the items to be displayed in the system context menu.

When passed, items will be shown regardless of the state of text input. For example, [IOSSystemContextMenuItemCopy] will produce a copy button even when there is no selection to copy. Use [EditableTextState] and/or the result of [getDefaultItems] to add and remove items based on the state of the input.

Defaults to the result of [getDefaultItems].

To add custom menu items, pass [IOSSystemContextMenuItemCustom] instances in the [items] list. Each custom item requires a title and an onPressed callback.

See also:

- [IOSSystemContextMenuItemCustom], which creates custom menu items.

### onSystemHide
Called when the system hides this context menu.

For example, tapping outside of the context menu typically causes the system to hide the menu.

This is not called when showing a new system context menu causes another to be hidden.

