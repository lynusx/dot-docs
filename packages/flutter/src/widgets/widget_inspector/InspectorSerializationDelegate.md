---
title: InspectorSerializationDelegate
slug: InspectorSerializationDelegate-class
---

A delegate that configures how a hierarchy of [DiagnosticsNode]s are serialized by the Flutter Inspector.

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

Creates an [InspectorSerializationDelegate] that serialize [DiagnosticsNode] for Flutter Inspector service.

## 实例属性

### addAdditionalPropertiesCallback
Callback to add additional experimental serialization properties.

This callback can be used to customize the serialization of DiagnosticsNode objects for experimental features in widget inspector clients such as [Dart DevTools](https://github.com/flutter/devtools).

### groupName
Optional [groupName] parameter which indicates that the json should contain live object ids.

Object ids returned as part of the json will remain live at least until [WidgetInspectorService.disposeGroup()] is called on [groupName].

### inDisableWidgetInspectorScope
If true, tree nodes will not be reported in responses until an EnableWidgetInspectorScope is encountered.

### maxDescendantsTruncatableNode
Maximum descendants of [DiagnosticsNode] before truncating.

### service
Service used by GUI tools to interact with the [WidgetInspector].

### summaryTree
Whether the tree should only include nodes created by the local project.

