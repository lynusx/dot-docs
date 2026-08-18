---
title: sleep
slug: sleep-function
---

```dart
void sleep(Duration duration)
```

Sleep for the duration specified in [duration].

Use this with care, as no asynchronous operations can be processed in a isolate while it is blocked in a [sleep] call.

```dart
var duration = const Duration(seconds: 5);
print('Start sleeping');
sleep(duration);
print('5 seconds has passed');
```
