---
title: SliverOverlapAbsorberHandle
slug: SliverOverlapAbsorberHandle-class
---

Handle to provide to a [SliverOverlapAbsorber], a [SliverOverlapInjector], and an [NestedScrollViewViewport], to shift overlap in a [NestedScrollView].

A particular [SliverOverlapAbsorberHandle] can only be assigned to a single [SliverOverlapAbsorber] at a time. It can also be (and normally is) assigned to one or more [SliverOverlapInjector]s, which must be later descendants of the same [NestedScrollViewViewport] as the [SliverOverlapAbsorber]. The [SliverOverlapAbsorber] must be a direct descendant of the [NestedScrollViewViewport], taking part in the same sliver layout. (The [SliverOverlapInjector] can be a descendant that takes part in a nested scroll view's sliver layout.)

Whenever the [NestedScrollViewViewport] is marked dirty for layout, it will cause its assigned [SliverOverlapAbsorberHandle] to fire notifications. It is the responsibility of the [SliverOverlapInjector]s (and any other clients) to mark themselves dirty when this happens, in case the geometry subsequently changes during layout.

See also:

- [NestedScrollView], which uses a [NestedScrollViewViewport] and a [SliverOverlapAbsorber] to align its children, and which shows sample usage for this class.

## 构造函数

### new

```dart
SliverOverlapAbsorberHandle()
```

Creates a [SliverOverlapAbsorberHandle].

## 实例属性

### layoutExtent
no setter
The current amount of overlap being absorbed by the [SliverOverlapAbsorber].

This corresponds to the [SliverGeometry.layoutExtent] of the child of the [SliverOverlapAbsorber].

This is updated during the layout of the [SliverOverlapAbsorber]. It should not change at any other time. No notifications are sent when it changes; clients (e.g. [SliverOverlapInjector]s) are responsible for marking themselves dirty whenever this object sends notifications, which happens any time the [SliverOverlapAbsorber] might subsequently change the value during that layout.

### scrollExtent
no setter
The total scroll extent of the gap being absorbed by the [SliverOverlapAbsorber].

This corresponds to the [SliverGeometry.scrollExtent] of the child of the [SliverOverlapAbsorber].

This is updated during the layout of the [SliverOverlapAbsorber]. It should not change at any other time. No notifications are sent when it changes; clients (e.g. [SliverOverlapInjector]s) are responsible for marking themselves dirty whenever this object sends notifications, which happens any time the [SliverOverlapAbsorber] might subsequently change the value during that layout.

