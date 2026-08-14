---
title: RepetitiveStackFrameFilter
slug: RepetitiveStackFrameFilter-class
---

一个 [StackFilter]，基于重复出现的 [PartialStackFrame] 列表进行过滤。

另请参阅：

- [FlutterError.addDefaultStackFilter]，一个用于为 [FlutterError.defaultStackFilter] 注册额外堆栈过滤器的方法。
- [StackFrame]，一个有助于解析堆栈帧的类。
- [PartialStackFrame]，一个有助于将部分方法信息与堆栈帧进行匹配的类。

## 构造函数

### new

```dart
const RepetitiveStackFrameFilter({
  required List<PartialStackFrame> frames,
  required String replacement,
})
```

创建一个新的 RepetitiveStackFrameFilter。

## 实例属性

### frames

此重复堆栈模式的形状。

### numFrames

no setter
此模式中的帧数量。

### replacement

用于替换这些帧的字符串。

如果同一个替换字符串连续被使用多次，[FlutterError.defaultStackFilter] 会在此行之后插入一个重复次数，而不是重复输出该行。
