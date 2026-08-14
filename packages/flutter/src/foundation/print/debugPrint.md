---
title: debugPrint
slug: debugPrint-variable
---

将一条消息打印到控制台，可通过 "flutter" 工具的 "logs" 命令（`flutter logs`）查看。

即使在[发布模式](https://docs.flutter.dev/testing/build-modes#release)下，[debugPrint] 函数依然会输出日志到控制台。按照惯例，调用 [debugPrint] 时应处于调试模式检查或断言内部：

```dart
if (kDebugMode) {
  debugPrint('A useful message');
}
```

另请参阅：

- [DebugPrintCallback]，了解函数参数与用法细节。
- [debugPrintThrottled]，默认实现。
- [ErrorToConsoleDumper]，用于将错误消息转储到控制台。
