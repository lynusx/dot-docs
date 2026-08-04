---
title: Timeline
slug: Timeline-class
---

Add to the timeline.

[Timeline]'s methods add synchronous events to the timeline. When generating a timeline in Chrome's tracing format, using [Timeline] generates "Complete" events. [Timeline]'s [startSync] and [finishSync] can be used explicitly, or implicitly by wrapping a closure in [timeSync]. For example:

```dart
Timeline.startSync("Doing Something");
doSomething();
Timeline.finishSync();
```

Or:

```dart
Timeline.timeSync("Doing Something", () {
  doSomething();
});
```

## 静态属性

### now
no setter
The current time stamp from the clock used by the timeline. Units are microseconds.

When run on the Dart VM, uses the same monotonic clock as the embedding API's `Dart_TimelineGetMicros`.

## 静态方法

### finishSync

```dart
void finishSync()
```

Finish the last synchronous operation that was started.

### instantSync

```dart
void instantSync(String name, {Map? arguments})
```

Emit an instant event.

### startSync

```dart
void startSync(String name, {Map? arguments, Flow? flow})
```

Start a synchronous operation labeled [name]. Optionally takes a [Map] of [arguments]. This slice may also optionally be associated with a [Flow] event. This operation must be finished before returning to the event queue.

### timeSync

```dart
T timeSync(
  String name,
  TimelineSyncFunction<T> function, {
  Map? arguments,
  Flow? flow,
})
```

A utility method to time a synchronous [function]. Internally calls [function] bracketed by calls to [startSync] and [finishSync].

