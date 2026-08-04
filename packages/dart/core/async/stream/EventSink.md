---
title: EventSink
slug: EventSink-class
---

A [Sink] that supports adding errors.

This makes it suitable for capturing the results of asynchronous computations, which can complete with a value or an error.

The [EventSink] has been designed to handle asynchronous events from [Stream]s. See, for example, [Stream.eventTransformed] which uses `EventSink`s to transform events.

## 实例方法

### add

```dart
void add(T event)
```

Adds a data [event] to the sink.

Must not be called on a closed sink.

### addError

```dart
void addError(Object error, [StackTrace? stackTrace])
```

Adds an [error] to the sink.

Must not be called on a closed sink.

### close

```dart
void close()
```

Closes the sink.

Calling this method more than once is allowed, but does nothing.

Neither [add] nor [addError] must be called after this method.

