---
title: ObjectEvent
slug: ObjectEvent-class
---

对象的生命周期事件。

## 构造函数

### new

```dart
ObjectEvent({required Object object})
```

创建一个 [ObjectEvent] 实例。

## 实例属性

### object

对该对象的引用。

不应将此引用存储在任何长期存在的地方，因为这会妨碍垃圾回收。

## 实例方法

### toMap

```dart
Map<Object, Map<String, Object>> toMap()
```

该事件以一种纯 Dart 库也能接受的形式表示，从而不依赖于 Flutter。

该方法使如下代码成为可能：

```dart
void myDartMethod(Map<Object, Map<String, Object>> event) {}
FlutterMemoryAllocations.instance
  .addListener((ObjectEvent event) => myDartMethod(event.toMap()));
```
