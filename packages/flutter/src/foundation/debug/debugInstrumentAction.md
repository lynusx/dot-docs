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

运行指定的 [action]，当 [debugInstrumentationEnabled] 为 true 时，在调试构建中计时该操作耗时。

计时结果会通过 [debugPrint] 打印到日志中。在非调试构建中，或当 [debugInstrumentationEnabled] 为 false 时，此函数会直接运行 [action] 而不进行任何计时。

返回运行 [action] 的结果。

另请参阅：

- [Timeline]，用于记录同步跟踪事件，以 Chrome 的跟踪格式进行可视化。此方法不会隐式添加任何时间线事件。
