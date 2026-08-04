---
title: ListWheelChildManager
slug: ListWheelChildManager-class
---

A delegate used by [RenderListWheelViewport] to manage its children.

[RenderListWheelViewport] during layout will ask the delegate to create children that are visible in the viewport and remove those that are not.

## 实例属性

### childCount
no setter
The maximum number of children that can be provided to [RenderListWheelViewport].

If non-null, the children will have index in the range `[0, childCount - 1]`.

If null, then there's no explicit limits to the range of the children except that it has to be contiguous. If [childExistsAt] for a certain index returns false, that index is already past the limit.

## 实例方法

### childExistsAt

```dart
bool childExistsAt(int index)
```

Checks whether the delegate is able to provide a child widget at the given index.

This function is not about whether the child at the given index is attached to the [RenderListWheelViewport] or not.

### createChild

```dart
void createChild(int index, {required RenderBox? after})
```

Creates a new child at the given index and updates it to the child list of [RenderListWheelViewport]. If no child corresponds to `index`, then do nothing.

It is possible to create children with negative indices.

### removeChild

```dart
void removeChild(RenderBox child)
```

Removes the child element corresponding with the given RenderBox.

