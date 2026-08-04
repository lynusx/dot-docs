---
title: RenderSliverBoxChildManager
slug: RenderSliverBoxChildManager-class
---

A delegate used by [RenderSliverMultiBoxAdaptor] to manage its children.

[RenderSliverMultiBoxAdaptor] objects reify their children lazily to avoid spending resources on children that are not visible in the viewport. This delegate lets these objects create and remove children as well as estimate the total scroll offset extent occupied by the full child list.

## 实例属性

### childCount
no setter
Called to obtain a precise measure of the total number of children.

Must return the number that is one greater than the greatest `index` for which `createChild` will actually create a child.

This is used when [createChild] cannot add a child for a positive `index`, to determine the precise dimensions of the sliver. It must return an accurate and precise non-null value. It will not be called if [createChild] is always able to create a child (e.g. for an infinite list).

### estimatedChildCount
no setter
The best available estimate of [childCount], or null if no estimate is available.

This differs from [childCount] in that [childCount] never returns null (and must not be accessed if the child count is not yet available, meaning the [createChild] method has not been provided an index that does not create a child).

See also:

- [SliverChildDelegate.estimatedChildCount], to which this getter defers.

## 实例方法

### createChild

```dart
void createChild(int index, {required RenderBox? after})
```

Called during layout when a new child is needed. The child should be inserted into the child list in the appropriate position, after the `after` child (at the start of the list if `after` is null). Its index and scroll offsets will automatically be set appropriately.

The `index` argument gives the index of the child to show. It is possible for negative indices to be requested. For example: if the user scrolls from child 0 to child 10, and then those children get much smaller, and then the user scrolls back up again, this method will eventually be asked to produce a child for index -1.

If no child corresponds to `index`, then do nothing.

Which child is indicated by index zero depends on the [GrowthDirection] specified in the `constraints` of the [RenderSliverMultiBoxAdaptor]. For example if the children are the alphabet, then if [SliverConstraints.growthDirection] is [GrowthDirection.forward] then index zero is A, and index 25 is Z. On the other hand if [SliverConstraints.growthDirection] is [GrowthDirection.reverse] then index zero is Z, and index 25 is A.

During a call to [createChild] it is valid to remove other children from the [RenderSliverMultiBoxAdaptor] object if they were not created during this frame and have not yet been updated during this frame. It is not valid to add any other children to this render object.

### debugAssertChildListLocked

```dart
bool debugAssertChildListLocked()
```

In debug mode, asserts that this manager is not expecting any modifications to the [RenderSliverMultiBoxAdaptor]'s child list.

This function always returns true.

The manager is not required to track whether it is expecting modifications to the [RenderSliverMultiBoxAdaptor]'s child list and can return true without making any assertions.

### didAdoptChild

```dart
void didAdoptChild(RenderBox child)
```

Called during [RenderSliverMultiBoxAdaptor.adoptChild] or [RenderSliverMultiBoxAdaptor.move].

Subclasses must ensure that the [SliverMultiBoxAdaptorParentData.index] field of the child's [RenderObject.parentData] accurately reflects the child's index in the child list after this function returns.

### didFinishLayout

```dart
void didFinishLayout()
```

Called at the end of layout to indicate that layout is now complete.

### didStartLayout

```dart
void didStartLayout()
```

Called at the beginning of layout to indicate that layout is about to occur.

### estimateMaxScrollOffset

```dart
double estimateMaxScrollOffset(
  SliverConstraints constraints, {
  int? firstIndex,
  int? lastIndex,
  double? leadingScrollOffset,
  double? trailingScrollOffset,
})
```

Called to estimate the total scrollable extents of this object.

Must return the total distance from the start of the child with the earliest possible index to the end of the child with the last possible index.

### removeChild

```dart
void removeChild(RenderBox child)
```

Remove the given child from the child list.

Called by [RenderSliverMultiBoxAdaptor.collectGarbage], which itself is called from [RenderSliverMultiBoxAdaptor]'s `performLayout`.

The index of the given child can be obtained using the [RenderSliverMultiBoxAdaptor.indexOf] method, which reads it from the [SliverMultiBoxAdaptorParentData.index] field of the child's [RenderObject.parentData].

### setDidUnderflow

```dart
void setDidUnderflow(bool value)
```

Called during layout to indicate whether this object provided insufficient children for the [RenderSliverMultiBoxAdaptor] to fill the [SliverConstraints.remainingPaintExtent].

Typically called unconditionally at the start of layout with false and then later called with true when the [RenderSliverMultiBoxAdaptor] fails to create a child required to fill the [SliverConstraints.remainingPaintExtent].

Useful for subclasses to determine whether newly added children could affect the visible contents of the [RenderSliverMultiBoxAdaptor].

