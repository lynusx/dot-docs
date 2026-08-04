---
title: ContainerRenderObjectMixin
slug: ContainerRenderObjectMixin-mixin
---

Generic mixin for render objects with a list of children.

Provides a child model for a render object subclass that has a doubly-linked list of children.

The [ChildType] specifies the type of the children (extending [RenderObject]), e.g. [RenderBox].

[ParentDataType] stores parent container data on its child render objects. It must extend [ContainerParentDataMixin], which provides the interface for visiting children. This data is populated by [RenderObject.setupParentData] implemented by the class using this mixin.

When using [RenderBox] as the child type, you will usually want to make use of [RenderBoxContainerDefaultsMixin] and extend [ContainerBoxParentData] for the parent data.

Moreover, this is a required mixin for render objects returned to [MultiChildRenderObjectWidget].

See also:

- [SlottedContainerRenderObjectMixin], which organizes its children in different named slots.

## 实例属性

### childCount
no setter
The number of children.

### firstChild
no setter
The first child in the child list.

### lastChild
no setter
The last child in the child list.

## 实例方法

### add

```dart
void add(ChildType child)
```

Append child to the end of this render object's child list.

### addAll

```dart
void addAll(List<ChildType>? children)
```

Add all the children to the end of this render object's child list.

### childAfter

```dart
ChildType? childAfter(ChildType child)
```

The next child after the given child in the child list.

### childBefore

```dart
ChildType? childBefore(ChildType child)
```

The previous child before the given child in the child list.

### debugValidateChild

```dart
bool debugValidateChild(RenderObject child)
```

Checks whether the given render object has the correct [runtimeType] to be a child of this render object.

Does nothing if assertions are disabled.

Always returns true.

### insert

```dart
void insert(ChildType child, {ChildType? after})
```

Insert child into this render object's child list after the given child.

If `after` is null, then this inserts the child at the start of the list, and the child becomes the new [firstChild].

### move

```dart
void move(ChildType child, {ChildType? after})
```

Move the given `child` in the child list to be after another child.

More efficient than removing and re-adding the child. Requires the child to already be in the child list at some position. Pass null for `after` to move the child to the start of the child list.

### remove

```dart
void remove(ChildType child)
```

Remove this child from the child list.

Requires the child to be present in the child list.

### removeAll

```dart
void removeAll()
```

Remove all their children from this render object's child list.

More efficient than removing them individually.

