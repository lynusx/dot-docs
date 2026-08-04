---
title: FlutterTimeline
slug: FlutterTimeline-class
---

Measures how long blocks of code take to run.

This class can be used as a drop-in replacement for [Timeline] as it provides methods compatible with [Timeline] signature-wise, and it has minimal overhead.

Provides [debugReset] and [debugCollect] methods that make it convenient to use in frame-oriented environment where collected metrics can be attributed to a frame, then aggregated into frame statistics, e.g. frame averages.

Forwards measurements to [Timeline] so they appear in Flutter DevTools.

## 静态属性

### debugCollectionEnabled
no setter
Whether block timings are collected and can be retrieved using the [debugCollect] method.

This is always false in release mode.

### debugCollectionEnabled
Enables metric collection.

Metric collection can only be enabled in non-release modes. It is most useful in profile mode where application performance is representative of a deployed application.

When disabled, resets collected data by calling [debugReset].

Throws a [StateError] if invoked in release mode.

### now
no setter
The current time stamp from the clock used by the timeline in microseconds.

When run on the Dart VM, uses the same monotonic clock as the embedding API's `Dart_TimelineGetMicros`.

When run on the web, uses `window.performance.now`.

This is a drop-in replacement for [Timeline.now].

## 静态方法

### debugCollect

```dart
AggregatedTimings debugCollect()
```

Returns timings collected since [debugCollectionEnabled] was set to true, since the previous [debugCollect], or since the previous [debugReset], whichever was last.

Resets the collected timings.

This is only meant to be used in non-release modes, typically in profile mode that provides timings close to release mode timings.

### debugReset

```dart
void debugReset()
```

Forgets all previously collected timing data.

Use this method to scope metrics to a frame, a pointer event, or any other event. To do that, call [debugReset] at the start of the event, then call [debugCollect] at the end of the event.

This is only meant to be used in non-release modes.

### finishSync

```dart
void finishSync()
```

Finish the last synchronous operation that was started.

This is a drop-in replacement for [Timeline.finishSync].

### instantSync

```dart
void instantSync(String name, {Map<String, Object?>? arguments})
```

Emit an instant event.

This is a drop-in replacement for [Timeline.instantSync].

### startSync

```dart
void startSync(
  String name, {
  Map<String, Object?>? arguments,
  Flow? flow,
})
```

Start a synchronous operation labeled `name`.

Optionally takes a map of `arguments`. This slice may also optionally be associated with a [Flow] event. This operation must be finished by calling [finishSync] before returning to the event queue.

This is a drop-in replacement for [Timeline.startSync].

### timeSync

```dart
T timeSync(
  String name,
  TimelineSyncFunction<T> function, {
  Map<String, Object?>? arguments,
  Flow? flow,
})
```

A utility method to time a synchronous `function`.

Internally calls `function` bracketed by calls to [startSync] and [finishSync].

This is a drop-in replacement for [Timeline.timeSync].

