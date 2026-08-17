---
title: DiagnosticsDebugCreator
slug: DiagnosticsDebugCreator-class
---

通过包装 [RenderObject.debugCreator] 来创建 [DiagnosticsNode] 的类。

当 [RenderObject.debugCreator] 可用时，将 [DiagnosticsDebugCreator] 附加到 [FlutterErrorDetails.informationCollector] 中，这样可以改善错误消息。

## 构造函数

### new

```dart
DiagnosticsDebugCreator(Object value)
```

创建一个 [DiagnosticsProperty]，其 [value] 初始化为输入的 [RenderObject.debugCreator]。
