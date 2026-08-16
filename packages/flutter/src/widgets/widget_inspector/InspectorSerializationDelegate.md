---
title: InspectorSerializationDelegate
slug: InspectorSerializationDelegate-class
---

一个配置 Flutter Inspector 如何序列化 [DiagnosticsNode] 层级结构的委托。

## 构造函数

### new

```dart
InspectorSerializationDelegate({
  String? groupName,
  bool summaryTree = false,
  int maxDescendantsTruncatableNode = -1,
  bool expandPropertyValues = true,
  int subtreeDepth = 1,
  bool includeProperties = false,
  required WidgetInspectorService service,
  Map<String, Object>? Function(
    DiagnosticsNode,
    InspectorSerializationDelegate,
  )?
  addAdditionalPropertiesCallback,
  bool inDisableWidgetInspectorScope = false,
})
```

创建一个为 Flutter Inspector 服务序列化 [DiagnosticsNode] 的 [InspectorSerializationDelegate]。

## 实例属性

### addAdditionalPropertiesCallback

用于添加额外实验性序列化属性的回调。

该回调可用于为组件检查器客户端（例如 [Dart DevTools](https://github.com/flutter/devtools)）中的实验性特性自定义 DiagnosticsNode 对象的序列化方式。

### groupName

可选的 [groupName] 参数，用于表明该 json 应包含存活对象 id。

作为 json 一部分返回的对象 id，至少会一直保持存活，直到针对 [groupName] 调用了 [WidgetInspectorService.disposeGroup()]。

### inDisableWidgetInspectorScope

如果为 true，在遇到 EnableWidgetInspectorScope 之前，树节点不会出现在响应中。

### maxDescendantsTruncatableNode

截断之前 [DiagnosticsNode] 所允许的最大后代数量。

### service

GUI 工具用于与 [WidgetInspector] 交互的服务。

### summaryTree

该树是否应只包含由本地项目创建的节点。
