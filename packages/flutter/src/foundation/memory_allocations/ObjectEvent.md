---
title: ObjectEvent
slug: ObjectEvent-class
---

A lifecycle event of an object.

## 构造函数

### new

```dart
ObjectEvent({required Object object})
```

Creates an instance of [ObjectEvent].

## 实例属性

### object
Reference to the object.

The reference should not be stored in any long living place as it will prevent garbage collection.

## 实例方法

### toMap

```dart
Map<Object, Map<String, Object>> toMap()
```

The representation of the event in a form, acceptable by a pure dart library, that cannot depend on Flutter.

The method enables code like:
```dart
void myDartMethod(Map<Object, Map<String, Object>> event) {}
FlutterMemoryAllocations.instance
  .addListener((ObjectEvent event) => myDartMethod(event.toMap()));
```

