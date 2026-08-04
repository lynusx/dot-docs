---
title: CustomClipper
slug: CustomClipper-class
---

An interface for providing custom clips.

This class is used by a number of clip widgets (e.g., [ClipRect] and [ClipPath]).

The [getClip] method is called whenever the custom clip needs to be updated.

The [shouldReclip] method is called when a new instance of the class is provided, to check if the new instance actually represents different information.

The most efficient way to update the clip provided by this class is to supply a `reclip` argument to the constructor of the [CustomClipper]. The custom object will listen to this animation and update the clip whenever the animation ticks, avoiding both the build and layout phases of the pipeline.

See also:

- [ClipRect], which can be customized with a [CustomClipper<Rect>].
- [ClipRRect], which can be customized with a [CustomClipper<RRect>].
- [ClipOval], which can be customized with a [CustomClipper<Rect>].
- [ClipPath], which can be customized with a [CustomClipper<Path>].
- [ShapeBorderClipper], for specifying a clip path using a [ShapeBorder].

## 构造函数

### new

```dart
const CustomClipper({Listenable? reclip})
```

Creates a custom clipper.

The clipper will update its clip whenever [reclip] notifies its listeners.

## 实例方法

### addListener

```dart
void addListener(VoidCallback listener)
```

override
Register a closure to be notified when it is time to reclip.

The [CustomClipper] implementation merely forwards to the same method on the [Listenable] provided to the constructor in the `reclip` argument, if it was not null.

### getApproximateClipRect

```dart
Rect getApproximateClipRect(Size size)
```

Returns an approximation of the clip returned by [getClip], as an axis-aligned Rect. This is used by the semantics layer to determine whether widgets should be excluded.

By default, this returns a rectangle that is the same size as the RenderObject. If getClip returns a shape that is roughly the same size as the RenderObject (e.g. it's a rounded rectangle with very small arcs in the corners), then this may be adequate.

### getClip

```dart
T getClip(Size size)
```

Returns a description of the clip given that the render object being clipped is of the given size.

### removeListener

```dart
void removeListener(VoidCallback listener)
```

override
Remove a previously registered closure from the list of closures that the object notifies when it is time to reclip.

The [CustomClipper] implementation merely forwards to the same method on the [Listenable] provided to the constructor in the `reclip` argument, if it was not null.

### shouldReclip

```dart
bool shouldReclip(covariant CustomClipper<T> oldClipper)
```

Called whenever a new instance of the custom clipper delegate class is provided to the clip object, or any time that a new clip object is created with a new instance of the custom clipper delegate class (which amounts to the same thing, because the latter is implemented in terms of the former).

If the new instance represents different information than the old instance, then the method should return true, otherwise it should return false.

If the method returns false, then the [getClip] call might be optimized away.

It's possible that the [getClip] method will get called even if [shouldReclip] returns false or if the [shouldReclip] method is never called at all (e.g. if the box changes size).

