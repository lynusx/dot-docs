---
title: DiagnosticsDebugCreator
slug: DiagnosticsDebugCreator-class
---

A class that creates [DiagnosticsNode] by wrapping [RenderObject.debugCreator].

Attach a [DiagnosticsDebugCreator] into [FlutterErrorDetails.informationCollector] when a [RenderObject.debugCreator] is available. This will lead to improved error message.

## 构造函数

### new

```dart
DiagnosticsDebugCreator(Object value)
```

Create a [DiagnosticsProperty] with its [value] initialized to input [RenderObject.debugCreator].

