---
title: StreamSink
slug: StreamSink-class
---

A object that accepts stream events both synchronously and asynchronously.

A [StreamSink] combines the methods from [StreamConsumer] and [EventSink].

The [EventSink] methods can't be used while the [addStream] is called. As soon as the [addStream]'s [Future] completes with a value, the [EventSink] methods can be used again.

If [addStream] is called after any of the [EventSink] methods, it'll be delayed until the underlying system has consumed the data added by the [EventSink] methods.

When [EventSink] methods are used, the [done] [Future] can be used to catch any errors.

When [close] is called, it will return the [done] [Future].

## 实例属性

### done

no setter
Return a future which is completed when the [StreamSink] is finished.

If the `StreamSink` fails with an error, perhaps in response to adding events using [add], [addError] or [close], the [done] future will complete with that error.

Otherwise, the returned future will complete when either:

- all events have been processed and the sink has been closed, or
- the sink has otherwise been stopped from handling more events (for example by canceling a stream subscription).

## 实例方法

### close

```dart
Future close()
```

Tells the stream sink that no further streams will be added.

This allows the stream sink to complete any remaining work and release resources that are no longer needed

Returns a future which is completed when the stream sink has shut down. If cleaning up can fail, the error may be reported in the returned future, otherwise it completes with `null`.

Returns the same future as [done].

The stream sink may close before the [close] method is called, either due to an error or because it is itself providing events to someone who has stopped listening. In that case, the [done] future is completed first, and the `close` method will return the `done` future when called.

Unifies [StreamConsumer.close] and [EventSink.close] which both mark their object as not expecting any further events.
