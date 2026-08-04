---
title: debugTransformDebugCreator
slug: debugTransformDebugCreator-function
---

```dart
Iterable<DiagnosticsNode> debugTransformDebugCreator(
  Iterable<DiagnosticsNode> properties,
)
```

Transformer to parse and gather information about [DiagnosticsDebugCreator].

This function will be registered to [FlutterErrorDetails.propertiesTransformers] in [WidgetsBinding.initInstances].

This is meant to be called only in debug mode. In other modes, it yields an empty list.

