---
title: RenderSliverMultiBoxAdaptor
slug: RenderSliverMultiBoxAdaptor-class
---

A sliver with multiple box children.

[RenderSliverMultiBoxAdaptor] is a base class for slivers that have multiple box children. The children are managed by a [RenderSliverBoxChildManager], which lets subclasses create children lazily during layout. Typically subclasses will create only those children that are actually needed to fill the [SliverConstraints.remainingPaintExtent].

The contract for adding and removing children from this render object is more strict than for normal render objects:

- Children can be removed except during a layout pass if they have already been laid out during that layout pass.
- Children cannot be added except during a call to [childManager], and then only if there is no child corresponding to that index (or the child corresponding to that index was first removed).

See also:

- [RenderSliverToBoxAdapter], which has a single box child.
- [RenderSliverList], which places its children in a linear array.
- [RenderSliverFixedExtentList], which places its children in a linear array with a fixed extent in the main axis.
- [RenderSliverGrid], which places its children in arbitrary positions.

## 构造函数

### new

```dart
RenderSliverMultiBoxAdaptor({
  required RenderSliverBoxChildManager childManager,
})
```

Creates a sliver with multiple box children.

## 实例属性

### childManager
no setter
The delegate that manages the children of this object.

Rather than having a concrete list of children, a [RenderSliverMultiBoxAdaptor] uses a [RenderSliverBoxChildManager] to create children during layout in order to fill the [SliverConstraints.remainingPaintExtent].

### debugChildIntegrityEnabled
no setter
Indicates whether integrity check is enabled.

Setting this property to true will immediately perform an integrity check.

The integrity check consists of:

1. Verify that the children index in childList is in ascending order. 2. Verify that there is no dangling keepalive child as the result of [move].

## 实例方法

### addInitialChild

```dart
bool addInitialChild({int index = 0, double layoutOffset = 0.0})
```

Called during layout to create and add the child with the given index and scroll offset.

Calls [RenderSliverBoxChildManager.createChild] to actually create and add the child if necessary. The child may instead be obtained from a cache; see [SliverMultiBoxAdaptorParentData.keepAlive].

Returns false if there was no cached child and `createChild` did not add any child, otherwise returns true.

Does not layout the new child.

When this is called, there are no visible children, so no children can be removed during the call to `createChild`. No child should be added during that call either, except for the one that is created and returned by `createChild`.

### calculateLeadingGarbage

```dart
int calculateLeadingGarbage({required int firstIndex})
```

Returns the number of children preceding the `firstIndex` that need to be garbage collected.

See also:

- [collectGarbage], which takes the leading and trailing number of children to be garbage collected.
- [calculateTrailingGarbage], which similarly returns the number of trailing children to be garbage collected.

### calculateTrailingGarbage

```dart
int calculateTrailingGarbage({required int lastIndex})
```

Returns the number of children following the `lastIndex` that need to be garbage collected.

See also:

- [collectGarbage], which takes the leading and trailing number of children to be garbage collected.
- [calculateLeadingGarbage], which similarly returns the number of leading children to be garbage collected.

### collectGarbage

```dart
void collectGarbage(int leadingGarbage, int trailingGarbage)
```

Called after layout with the number of children that can be garbage collected at the head and tail of the child list.

Children whose [SliverMultiBoxAdaptorParentData.keepAlive] property is set to true will be removed to a cache instead of being dropped.

This method also collects any children that were previously kept alive but are now no longer necessary. As such, it should be called every time [performLayout] is run, even if the arguments are both zero.

See also:

- [calculateLeadingGarbage], which can be used to determine `leadingGarbage` here.
- [calculateTrailingGarbage], which can be used to determine `trailingGarbage` here.

### debugAssertChildListIsNonEmptyAndContiguous

```dart
bool debugAssertChildListIsNonEmptyAndContiguous()
```

Asserts that the reified child list is not empty and has a contiguous sequence of indices.

Always returns true.

### indexOf

```dart
int indexOf(RenderBox child)
```

Returns the index of the given child, as given by the [SliverMultiBoxAdaptorParentData.index] field of the child's [parentData].

### insertAndLayoutChild

```dart
RenderBox? insertAndLayoutChild(
  BoxConstraints childConstraints, {
  required RenderBox? after,
  bool parentUsesSize = false,
})
```

Called during layout to create, add, and layout the child after the given child.

Calls [RenderSliverBoxChildManager.createChild] to actually create and add the child if necessary. The child may instead be obtained from a cache; see [SliverMultiBoxAdaptorParentData.keepAlive].

Returns the new child. It is the responsibility of the caller to configure the child's scroll offset.

Children after the `after` child may be removed in the process. Only the new child may be added.

### insertAndLayoutLeadingChild

```dart
RenderBox? insertAndLayoutLeadingChild(
  BoxConstraints childConstraints, {
  bool parentUsesSize = false,
})
```

Called during layout to create, add, and layout the child before [firstChild].

Calls [RenderSliverBoxChildManager.createChild] to actually create and add the child if necessary. The child may instead be obtained from a cache; see [SliverMultiBoxAdaptorParentData.keepAlive].

Returns the new child or null if no child was obtained.

The child that was previously the first child, as well as any subsequent children, may be removed by this call if they have not yet been laid out during this layout pass. No child should be added during that call except for the one that is created and returned by `createChild`.

### paintExtentOf

```dart
double paintExtentOf(RenderBox child)
```

Returns the dimension of the given child in the main axis, as given by the child's [RenderBox.size] property. This is only valid after layout.

