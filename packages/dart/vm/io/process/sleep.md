---
title: sleep
slug: sleep-function
---

```dart
void sleep(Duration duration)
```

按 [duration] 指定的时长休眠。

请谨慎使用此方法，因为在 isolate 因调用 [sleep] 而阻塞期间，无法处理任何异步操作。

```dart
var duration = const Duration(seconds: 5);
print('Start sleeping');
sleep(duration);
print('5 seconds has passed');
```
