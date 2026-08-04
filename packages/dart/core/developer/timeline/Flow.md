---
title: Flow
slug: Flow-class
---

A class to represent Flow events.

[Flow] objects are used to thread flow events between timeline slices, for example, those created with the [Timeline] class below. Adding [Flow] objects cause arrows to be drawn between slices in Chrome's trace viewer. The arrows start at e.g [Timeline] events that are passed a [Flow.begin] object, go through [Timeline] events that are passed a [Flow.step] object, and end at [Timeline] events that are passed a [Flow.end] object, all having the same [Flow.id]. For example:

```dart
var flow = Flow.begin();
Timeline.timeSync('flow_test', () {
  doSomething();
}, flow: flow);

Timeline.timeSync('flow_test', () {
  doSomething();
}, flow: Flow.step(flow.id));

Timeline.timeSync('flow_test', () {
  doSomething();
}, flow: Flow.end(flow.id));
```

## 静态方法

### begin

```dart
Flow begin({int? id})
```

A "begin" Flow event.

When passed to a [Timeline] method, generates a "begin" Flow event. If [id] is not provided, an id that conflicts with no other Dart-generated flow id's will be generated.

### end

```dart
Flow end(int id)
```

An "end" Flow event.

When passed to a [Timeline] method, generates a "end" Flow event. The [id] argument is required. It can come either from another [Flow] event, or some id that comes from the environment.

### step

```dart
Flow step(int id)
```

A "step" Flow event.

When passed to a [Timeline] method, generates a "step" Flow event. The [id] argument is required. It can come either from another [Flow] event, or some id that comes from the environment.

## 实例属性

### id
The flow id of the flow event.

