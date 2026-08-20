---
title: log
slug: log-function
---

```dart
void log(
  String message, {
  DateTime? time,
  int? sequenceNumber,
  int level = 0,
  String name = '',
  Zone? zone,
  Object? error,
  StackTrace? stackTrace,
})
```

发出一条日志事件，可通过 DevTools 的[日志视图](https://docs.flutter.dev/tools/devtools/logging)查看。

此函数的设计目标是尽量贴近 `package:logging` 所收集的日志信息。

- [message] 为日志消息
- [time]（可选）为时间戳
- [sequenceNumber]（可选）为单调递增的序列号
- [level]（可选）为严重级别（取值范围为 0 到 2000）；具体取值范围可参阅 `package:logging` 中 `Level` 类的说明
- [name]（可选）为日志消息来源的名称
- [zone]（可选）为发出该日志时所在的 zone
- [error]（可选）为与该日志事件关联的错误对象
- [stackTrace]（可选）为与该日志事件关联的堆栈跟踪
