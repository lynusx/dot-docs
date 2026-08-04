---
title: RepetitiveStackFrameFilter
slug: RepetitiveStackFrameFilter-class
---

A [StackFilter] that filters based on repeating lists of [PartialStackFrame]s.

See also:

- [FlutterError.addDefaultStackFilter], a method to register additional stack filters for [FlutterError.defaultStackFilter].
- [StackFrame], a class that can help with parsing stack frames.
- [PartialStackFrame], a class that helps match partial method information to a stack frame.

## 构造函数

### new

```dart
const RepetitiveStackFrameFilter({
  required List<PartialStackFrame> frames,
  required String replacement,
})
```

Creates a new RepetitiveStackFrameFilter.

## 实例属性

### frames
The shape of this repetitive stack pattern.

### numFrames
no setter
The number of frames in this pattern.

### replacement
The string to replace the frames with.

If the same replacement string is used multiple times in a row, the [FlutterError.defaultStackFilter] will insert a repeat count after this line rather than repeating it.

