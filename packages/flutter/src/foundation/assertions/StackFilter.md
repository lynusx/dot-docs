---
title: StackFilter
slug: StackFilter-class
---

A class that filters stack frames for additional filtering on [FlutterError.defaultStackFilter].

## 构造函数

### new

```dart
const StackFilter()
```

This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### filter

```dart
void filter(List<StackFrame> stackFrames, List<String?> reasons)
```

Filters the list of [StackFrame]s by updating corresponding indices in `reasons`.

To elide a frame or number of frames, set the string.

