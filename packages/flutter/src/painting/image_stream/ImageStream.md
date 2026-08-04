---
title: ImageStream
slug: ImageStream-class
---

A handle to an image resource.

ImageStream represents a handle to a [dart:ui.Image] object and its scale (together represented by an [ImageInfo] object). The underlying image object might change over time, either because the image is animating or because the underlying image resource was mutated.

ImageStream objects can also represent an image that hasn't finished loading.

ImageStream objects are backed by [ImageStreamCompleter] objects.

The [ImageCache] will consider an image to be live until the listener count drops to zero after adding at least one listener. The [ImageStreamCompleter.addOnLastListenerRemovedCallback] method is used for tracking this information.

See also:

- [ImageProvider], which has an example that includes the use of an [ImageStream] in a [Widget].

## 构造函数

### new

```dart
ImageStream()
```

Create an initially unbound image stream.

Once an [ImageStreamCompleter] is available, call [setCompleter].

## 实例属性

### completer
no setter
The completer that has been assigned to this image stream.

Generally there is no need to deal with the completer directly.

### key
no setter
Returns an object which can be used with `==` to determine if this [ImageStream] shares the same listeners list as another [ImageStream].

This can be used to avoid un-registering and re-registering listeners after calling [ImageProvider.resolve] on a new, but possibly equivalent, [ImageProvider].

The key may change once in the lifetime of the object. When it changes, it will go from being different than other [ImageStream]'s keys to potentially being the same as others'. No notification is sent when this happens.

## 实例方法

### addListener

```dart
void addListener(ImageStreamListener listener)
```

Adds a listener callback that is called whenever a new concrete [ImageInfo] object is available. If a concrete image is already available, this object will call the listener synchronously.

If the assigned [completer] completes multiple images over its lifetime, this listener will fire multiple times.

{@template flutter.painting.imageStream.addListener}
The listener will be passed a flag indicating whether a synchronous call occurred. If the listener is added within a render object paint function, then use this flag to avoid calling [RenderObject.markNeedsPaint] during a paint.

If a duplicate `listener` is registered N times, then it will be called N times when the image stream completes (whether because a new image is available or because an error occurs). Likewise, to remove all instances of the listener, [removeListener] would need to called N times as well.

When a `listener` receives an [ImageInfo] object, the `listener` is responsible for disposing of the [ImageInfo.image].
{@endtemplate}

### removeListener

```dart
void removeListener(ImageStreamListener listener)
```

Stops listening for events from this stream's [ImageStreamCompleter].

If [listener] has been added multiple times, this removes the _first_ instance of the listener.

### setCompleter

```dart
void setCompleter(ImageStreamCompleter value)
```

Assigns a particular [ImageStreamCompleter] to this [ImageStream].

This is usually done automatically by the [ImageProvider] that created the [ImageStream].

This method can only be called once per stream. To have an [ImageStream] represent multiple images over time, assign it a completer that completes several images in succession.

