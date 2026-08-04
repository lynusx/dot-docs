---
title: StreamBuilderBase
slug: StreamBuilderBase-class
---

Base class for widgets that build themselves based on interaction with a specified [Stream].

A [StreamBuilderBase] is stateful and maintains a summary of the interaction so far. The type of the summary and how it is updated with each interaction is defined by sub-classes.

Examples of summaries include:

- the running average of a stream of integers;
- the current direction and speed based on a stream of geolocation data;
- a graph displaying data points from a stream.

In general, the summary is the result of a fold computation over the data items and errors received from the stream along with pseudo-events representing termination or change of stream. The initial summary is specified by sub-classes by overriding [initial]. The summary updates on receipt of stream data and errors are specified by overriding [afterData] and [afterError], respectively. If needed, the summary may be updated on stream termination by overriding [afterDone]. Finally, the summary may be updated on change of stream by overriding [afterDisconnected] and [afterConnected].

`T` is the type of stream events.

`S` is the type of interaction summary.

See also:

- [StreamBuilder], which is specialized for the case where only the most recent interaction is needed for widget building.

## 构造函数

### new

```dart
const StreamBuilderBase({Key? key, required Stream<T>? stream})
```

Creates a [StreamBuilderBase] connected to the specified [stream].

## 实例属性

### stream
The asynchronous computation to which this builder is currently connected, possibly null. When changed, the current summary is updated using [afterDisconnected], if the previous stream was not null, followed by [afterConnected], if the new stream is not null.

## 实例方法

### afterConnected

```dart
S afterConnected(S current)
```

Returns an updated version of the [current] summary reflecting that we are now connected to a stream.

The default implementation returns [current] as is.

### afterData

```dart
S afterData(S current, T data)
```

Returns an updated version of the [current] summary following a data event.

Sub-classes must override this method to specify how the current summary is combined with the new data item in the fold computation.

### afterDisconnected

```dart
S afterDisconnected(S current)
```

Returns an updated version of the [current] summary reflecting that we are no longer connected to a stream.

The default implementation returns [current] as is.

### afterDone

```dart
S afterDone(S current)
```

Returns an updated version of the [current] summary following stream termination.

The default implementation returns [current] as is.

### afterError

```dart
S afterError(S current, Object error, StackTrace stackTrace)
```

Returns an updated version of the [current] summary following an error with a stack trace.

The default implementation returns [current] as is.

### build

```dart
Widget build(BuildContext context, S currentSummary)
```

Returns a Widget based on the [currentSummary].

### initial

```dart
S initial()
```

Returns the initial summary of stream interaction, typically representing the fact that no interaction has happened at all.

Sub-classes must override this method to provide the initial value for the fold computation.

