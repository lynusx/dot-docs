---
title: debugTransformDebugCreator
slug: debugTransformDebugCreator-function
---

```dart
Iterable<DiagnosticsNode> debugTransformDebugCreator(
  Iterable<DiagnosticsNode> properties,
)
```

用于解析并收集有关 [DiagnosticsDebugCreator] 信息的转换器。

该函数会在 [WidgetsBinding.initInstances] 中被注册到 [FlutterErrorDetails.propertiesTransformers]。

该函数只应在调试模式下被调用。在其他模式下，它会产出一个空列表。
