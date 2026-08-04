---
title: debugInstrumentAction
slug: debugInstrumentAction-function
---

```dart
Future<T> debugInstrumentAction(
  String description,
  Future<T> Function() action,
)
```

Runs the specified [action], timing how long the action takes in debug builds when [debugInstrumentationEnabled] is true.

The instrumentation will be printed to the logs using [debugPrint]. In non-debug builds, or when [debugInstrumentationEnabled] is false, this will run [action] without any instrumentation.

Returns the result of running [action].

See also:

- [Timeline], which is used to record synchronous tracing events for visualization in Chrome's tracing format. This method does not implicitly add any timeline events.

