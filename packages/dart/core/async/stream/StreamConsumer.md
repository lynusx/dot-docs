---
title: StreamConsumer
slug: StreamConsumer-class
---

Abstract interface for a "sink" accepting multiple entire streams.

A consumer can accept a number of consecutive streams using [addStream], and when no further data need to be added, the [close] method tells the consumer to complete its work and shut down.

The [Stream.pipe] accepts a `StreamConsumer` and will pass the stream to the consumer's [addStream] method. When that completes, it will call [close] and then complete its own returned future.

## 实例方法

### addStream

```dart
Future addStream(Stream<S> stream)
```

Consumes the elements of [stream].

Listens on [stream] and does something for each event.

Returns a future which is completed when the stream is done being added, and the consumer is ready to accept a new stream. No further calls to [addStream] or [close] should happen before the returned future has completed.

The consumer may stop listening to the stream after an error, it may consume all the errors and only stop at a done event, or it may be canceled early if the receiver don't want any further events.

If the consumer stops listening because of some error preventing it from continuing, it may report this error in the returned future, otherwise it will just complete the future with `null`.

### close

```dart
Future close()
```

Tells the consumer that no further streams will be added.

This allows the consumer to complete any remaining work and release resources that are no longer needed

Returns a future which is completed when the consumer has shut down. If cleaning up can fail, the error may be reported in the returned future, otherwise it completes with `null`.

