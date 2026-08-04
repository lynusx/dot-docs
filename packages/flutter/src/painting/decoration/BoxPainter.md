---
title: BoxPainter
slug: BoxPainter-class
---

A stateful class that can paint a particular [Decoration].

[BoxPainter] objects can cache resources so that they can be used multiple times.

Some resources used by [BoxPainter] may load asynchronously. When this happens, the [onChanged] callback will be invoked. To stop this callback from being called after the painter has been discarded, call [dispose].

## 构造函数

### new

```dart
const BoxPainter([VoidCallback? onChanged])
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### onChanged
Callback that is invoked if an asynchronously-loading resource used by the decoration finishes loading. For example, an image. When this is invoked, the [paint] method should be called again.

Resources might not start to load until after [paint] has been called, because they might depend on the configuration.

## 实例方法

### dispose

```dart
void dispose()
```

Discard any resources being held by the object.

The [onChanged] callback will not be invoked after this method has been called.

### paint

```dart
void paint(
  Canvas canvas,
  Offset offset,
  ImageConfiguration configuration,
)
```

Paints the [Decoration] for which this object was created on the given canvas using the given configuration.

The [ImageConfiguration] object passed as the third argument must, at a minimum, have a non-null [Size].

If this object caches resources for painting (e.g. [Paint] objects), the cache may be flushed when [paint] is called with a new configuration. For this reason, it may be more efficient to call [Decoration.createBoxPainter] for each different rectangle that is being painted in a particular frame.

For example, if a decoration's owner wants to paint a particular decoration once for its whole size, and once just in the bottom right, it might get two [BoxPainter] instances, one for each. However, when its size changes, it could continue using those same instances, since the previous resources would no longer be relevant and thus losing them would not be an issue.

Implementations should paint their decorations on the canvas in a rectangle whose top left corner is at the given `offset` and whose size is given by `configuration.size`.

When a [Decoration] is painted in a [Container] or [DecoratedBox] (which is what [Container] uses), the [ImageConfiguration.textDirection] property will be populated based on the ambient [Directionality].

