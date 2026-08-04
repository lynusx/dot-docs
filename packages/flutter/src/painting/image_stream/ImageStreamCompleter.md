---
title: ImageStreamCompleter
slug: ImageStreamCompleter-class
---

Base class for those that manage the loading of [dart:ui.Image] objects for [ImageStream]s.

[ImageStreamListener] objects are rarely constructed directly. Generally, an [ImageProvider] subclass will return an [ImageStream] and automatically configure it with the right [ImageStreamCompleter] when possible.

## 实例属性

### debugLabel
A string identifying the source of the underlying image.

### hasListeners
no setter
Whether any listeners are currently registered.

Clients should not depend on this value for their behavior, because having one listener's logic change when another listener happens to start or stop listening will lead to extremely hard-to-track bugs. Subclasses might use this information to determine whether to do any work when there are no listeners, however; for example, [MultiFrameImageStreamCompleter] uses it to determine when to iterate through frames of an animated image.

Typically this is used by overriding [addListener], checking if [hasListeners] is false before calling `super.addListener()`, and if so, starting whatever work is needed to determine when to notify listeners; and similarly, by overriding [removeListener], checking if [hasListeners] is false after calling `super.removeListener()`, and if so, stopping that same work.

The ephemeral error listeners (added through [addEphemeralErrorListener]) will not be taken into consideration in this property.

## 实例方法

### addEphemeralErrorListener

```dart
void addEphemeralErrorListener(ImageErrorListener listener)
```

Adds an error listener callback that is called when the first error is reported.

The callback will be removed automatically after the first successful image load or the first error - that is why it is called "ephemeral".

If a concrete image is already available, the listener will be discarded synchronously. If an error has been already reported, the listener will be notified synchronously.

The presence of a listener will affect neither the lifecycle of this object nor what [hasListeners] reports.

It is different from [addListener] in a few points: Firstly, this one only listens to errors, while [addListener] listens to all kinds of events. Secondly, this listener will be automatically removed according to the rules mentioned above, while [addListener] will need manual removal. Thirdly, this listener will not affect how this object is disposed, while any non-removed listener added via [addListener] will forbid this object from disposal.

When you want to know full information and full control, use [addListener]. When you only want to get notified for an error ephemerally, use this function.

See also:

- [addListener], which adds a full-featured listener and needs manual removal.

### addListener

```dart
void addListener(ImageStreamListener listener)
```

Adds a listener callback that is called whenever a new concrete [ImageInfo] object is available or an error is reported. If a concrete image is already available, or if an error has been already reported, this object will notify the listener synchronously.

If the [ImageStreamCompleter] completes multiple images over its lifetime, this listener's [ImageStreamListener.onImage] will fire multiple times.

{@macro flutter.painting.imageStream.addListener}

See also:

- [addEphemeralErrorListener], which adds an error listener that is automatically removed after first image load or error.

### addOnLastListenerRemovedCallback

```dart
void addOnLastListenerRemovedCallback(VoidCallback callback)
```

Adds a callback to call when [removeListener] results in an empty list of listeners and there are no [keepAlive] handles outstanding.

This callback will never fire if [removeListener] is never called.

### debugFillProperties

```dart
void debugFillProperties(DiagnosticPropertiesBuilder description)
```

override
Accumulates a list of strings describing the object's state. Subclasses should override this to have their information included in [toString].

### keepAlive

```dart
ImageStreamCompleterHandle keepAlive()
```

Creates an [ImageStreamCompleterHandle] that will prevent this stream from being disposed at least until the handle is disposed.

Such handles are useful when an image cache needs to keep a completer alive but does not itself have a listener subscribed, or when a widget that displays an image needs to temporarily unsubscribe from the completer but may re-subscribe in the future, for example when the [TickerMode] changes.

### maybeDispose

```dart
void maybeDispose()
```

Disposes this [ImageStreamCompleter] unless:

1. It is already disposed 2. It has listeners. 3. It has active "keep alive" handles.

### onDisposed

```dart
void onDisposed()
```

Called when this [ImageStreamCompleter] has actually been disposed.

Subclasses should override this if they need to clean up resources when they are disposed.

### removeListener

```dart
void removeListener(ImageStreamListener listener)
```

Stops the specified [listener] from receiving image stream events.

If [listener] has been added multiple times, this removes the _first_ instance of the listener.

Once all listeners have been removed and all [keepAlive] handles have been disposed, this image stream is no longer usable.

### removeOnLastListenerRemovedCallback

```dart
void removeOnLastListenerRemovedCallback(VoidCallback callback)
```

Removes a callback previously supplied to [addOnLastListenerRemovedCallback].

### reportError

```dart
void reportError({
  DiagnosticsNode? context,
  required Object exception,
  StackTrace? stack,
  InformationCollector? informationCollector,
  bool silent = false,
})
```

Calls all the registered error listeners to notify them of an error that occurred while resolving the image.

If no error listeners (listeners with an [ImageStreamListener.onError] specified) are attached, or if the handlers all rethrow the exception verbatim (with `throw exception`), a [FlutterError] will be reported using [FlutterError.reportError]. This report is suppressed if [ImageStreamListener] whose [ImageStreamListener.reportErrors] is false has ever been registered on this completer.

The `context` should be a string describing where the error was caught, in a form that will make sense in English when following the word "thrown", as in "thrown while obtaining the image from the network" (for the context "while obtaining the image from the network").

The `exception` is the error being reported; the `stack` is the [StackTrace] associated with the exception.

The `informationCollector` is a callback (of type [InformationCollector]) that is called when the exception is used by [FlutterError.reportError]. It is used to obtain further details to include in the logs, which may be expensive to collect, and thus should only be collected if the error is to be logged in the first place.

The `silent` argument causes the exception to not be reported to the logs in release builds, if passed to [FlutterError.reportError]. (It is still sent to error handlers.) It should be set to true if the error is one that is expected to be encountered in release builds, for example network errors. That way, logs on end-user devices will not have spurious messages, but errors during development will still be reported.

See [FlutterErrorDetails] for further details on these values.

### reportImageChunkEvent

```dart
void reportImageChunkEvent(ImageChunkEvent event)
```

Calls all the registered [ImageChunkListener]s (listeners with an [ImageStreamListener.onChunk] specified) to notify them of a new [ImageChunkEvent].

### setImage

```dart
void setImage(ImageInfo image)
```

Calls all the registered listeners to notify them of a new image.

