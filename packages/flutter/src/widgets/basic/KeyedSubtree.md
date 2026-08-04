---
title: KeyedSubtree
slug: KeyedSubtree-class
---

A widget that builds its child.

Useful for attaching a key to an existing widget.

## 构造函数

### new

```dart
const KeyedSubtree({Key? key, required Widget child})
```

Creates a widget that builds its child while assigning it a key.

This is useful when you want to preserve the state of a widget when it moves around in the widget tree by associating it with a consistent key.

### wrap

```dart
KeyedSubtree.wrap(Widget child, int childIndex)
```

Creates a KeyedSubtree for child with a key that's based on the child's existing key or childIndex.

## 静态方法

### ensureUniqueKeysForList

```dart
List<Widget> ensureUniqueKeysForList(
  List<Widget> items, {
  int baseIndex = 0,
})
```

Wrap each item in a KeyedSubtree whose key is based on the item's existing key or the sum of its list index and `baseIndex`.

## 实例属性

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

