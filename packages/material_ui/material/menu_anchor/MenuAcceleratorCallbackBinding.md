---
title: MenuAcceleratorCallbackBinding
slug: MenuAcceleratorCallbackBinding-class
---

An [InheritedWidget] that provides a descendant [MenuAcceleratorLabel] with the function to invoke when the accelerator is pressed.

This is used when creating your own custom menu item for use with [MenuAnchor] or [MenuBar]. Provided menu items such as [MenuItemButton] and [SubmenuButton] already supply this wrapper internally.

## 构造函数

### new

```dart
const MenuAcceleratorCallbackBinding({
  Key? key,
  VoidCallback? onInvoke,
  bool hasSubmenu = false,
  required Widget child,
})
```

Create a const [MenuAcceleratorCallbackBinding].

The [child] parameter is required.

## 静态方法

### maybeOf

```dart
MenuAcceleratorCallbackBinding? maybeOf(BuildContext context)
```

Returns the active [MenuAcceleratorCallbackBinding] in the given context, if any, and creates a dependency relationship that will rebuild the context when [onInvoke] changes.

If no [MenuAcceleratorCallbackBinding] is found, returns null.

See also:

- [of], which is similar, but asserts if no [MenuAcceleratorCallbackBinding] is found.

### of

```dart
MenuAcceleratorCallbackBinding of(BuildContext context)
```

Returns the active [MenuAcceleratorCallbackBinding] in the given context, and creates a dependency relationship that will rebuild the context when [onInvoke] changes.

If no [MenuAcceleratorCallbackBinding] is found, returns will assert in debug mode and throw an exception in release mode.

See also:

- [maybeOf], which is similar, but returns null if no [MenuAcceleratorCallbackBinding] is found.

## 实例属性

### hasSubmenu

Whether or not the associated label will host its own submenu or not.

This setting determines when accelerators are active, since accelerators for menu items that open submenus shouldn't be active when the submenu is open.

### onInvoke

The function that pressing the accelerator defined in a descendant [MenuAcceleratorLabel] will invoke.

If set to null, then the accelerator won't be enabled.
