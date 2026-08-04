---
title: InspectorReferenceData
slug: InspectorReferenceData-class
---

Structure to help reference count Dart objects referenced by a GUI tool using [WidgetInspectorService].

Does not hold the object from garbage collection.

## 构造函数

### new

```dart
InspectorReferenceData(Object object, String id)
```

Creates an instance of [InspectorReferenceData].

## 实例属性

### count
The number of times the object has been referenced.

### id
The id of the object in the widget inspector records.

### value
no setter
The value.

