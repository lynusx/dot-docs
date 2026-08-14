---
title: StackFilter
slug: StackFilter-class
---

一个用于在 [FlutterError.defaultStackFilter] 基础上对堆栈帧做额外过滤的类。

## 构造函数

### new

```dart
const StackFilter()
```

此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 实例方法

### filter

```dart
void filter(List<StackFrame> stackFrames, List<String?> reasons)
```

通过更新 `reasons` 中相应的索引来过滤 [StackFrame] 列表。

要省略某一帧或若干帧，设置对应的字符串即可。
