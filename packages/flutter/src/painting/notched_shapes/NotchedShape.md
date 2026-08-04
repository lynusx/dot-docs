---
title: NotchedShape
slug: NotchedShape-class
---

A shape with a notch in its outline.

Typically used as the outline of a 'host' widget to make a notch that accommodates a 'guest' widget. e.g the [BottomAppBar] may have a notch to accommodate the [FloatingActionButton].

See also:

- [ShapeBorder], which defines a shaped border without a dynamic notch.
- [AutomaticNotchedShape], an adapter from [ShapeBorder] to [NotchedShape].

## 构造函数

### new

```dart
const NotchedShape()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### getOuterPath

```dart
Path getOuterPath(Rect host, Rect? guest)
```

Creates a [Path] that describes the outline of the shape.

The `host` is the bounding rectangle of the shape.

The `guest` is the bounding rectangle of the shape for which a notch will be made. It is null when there is no guest.

