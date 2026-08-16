---
title: InspectorReferenceData
slug: InspectorReferenceData-class
---

用于帮助对使用 [WidgetInspectorService] 的 GUI 工具所引用的 Dart 对象进行引用计数的结构。

不会阻止该对象被垃圾回收。

## 构造函数

### new

```dart
InspectorReferenceData(Object object, String id)
```

创建一个 [InspectorReferenceData] 实例。

## 实例属性

### count

该对象被引用的次数。

### id

该对象在组件检查器记录中的 id。

### value

无 setter
该值。
