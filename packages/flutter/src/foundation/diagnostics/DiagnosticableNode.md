---
title: DiagnosticableNode
slug: DiagnosticableNode-class
---

[DiagnosticsNode] 的一种，会惰性调用关联的 [Diagnosticable] [value] 来实现 [getChildren] 和 [getProperties]。

## 构造函数

### new

```dart
DiagnosticableNode({
  String? name,
  required T value,
  required DiagnosticsTreeStyle? style,
})
```

创建描述某个 [Diagnosticable] 值的诊断信息。

## 实例属性

### builder

无 setter
获取当前节点的 [DiagnosticPropertiesBuilder]。

该结果会被缓存，以避免重复操作。
