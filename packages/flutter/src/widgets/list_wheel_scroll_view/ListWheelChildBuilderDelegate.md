---
title: ListWheelChildBuilderDelegate
slug: ListWheelChildBuilderDelegate-class
---

A delegate that supplies children for [ListWheelScrollView] using a builder callback.

[ListWheelScrollView] lazily constructs its children to avoid creating more children than are visible through the [Viewport]. This delegate provides children using an [IndexedWidgetBuilder] callback, so that the children do not have to be built until they are displayed.

## 构造函数

### new

```dart
ListWheelChildBuilderDelegate({
  required NullableIndexedWidgetBuilder builder,
  int? childCount,
})
```

Constructs the delegate from a builder callback.

## 实例属性

### builder
Called lazily to build children.

### childCount
{@template flutter.widgets.ListWheelChildBuilderDelegate.childCount}
If non-null, [childCount] is the maximum number of children that can be provided, and children are available from 0 to [childCount] - 1.

If null, then the lower and upper limit are not known. However the [builder] must provide children for a contiguous segment. If the builder returns null at some index, the segment terminates there.
{@endtemplate}

