---
title: RootWidget
slug: RootWidget-class
---

A widget for the root of the widget tree.

Exposes an [attach] method to attach the widget tree to a [BuildOwner]. That method also bootstraps the element tree.

Used by [WidgetsBinding.attachRootWidget] (which is indirectly called by [runApp]) to bootstrap applications.

## 构造函数

### new

```dart
const RootWidget({Key? key, Widget? child, String? debugShortDescription})
```

Creates a [RootWidget].

## 实例属性

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### debugShortDescription
A short description of this widget used by debugging aids.

## 实例方法

### attach

```dart
RootElement attach(BuildOwner owner, [RootElement? element])
```

Inflate this widget and attaches it to the provided [BuildOwner].

If `element` is null, this function will create a new element. Otherwise, the given element will have an update scheduled to switch to this widget.

Used by [WidgetsBinding.attachToBuildOwner] (which is indirectly called by [runApp]) to bootstrap applications.

