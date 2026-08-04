---
title: TimedBlock
slug: TimedBlock-class
---

Provides [start], [end], and [duration] of a named block of code, timed by [FlutterTimeline].

## 构造函数

### new

```dart
const TimedBlock({
  required String name,
  required double start,
  required double end,
})
```

Creates a timed block of code from a [name], [start], and [end].

The [name] should be sufficiently unique and descriptive for someone to easily tell which part of code was measured.

## 实例属性

### duration
no setter
How long the measured block of code took to execute in microseconds.

### end
The timestamp in microseconds that marks the end of the measured block of code.

### name
A readable label for a block of code that was measured.

This field should be sufficiently unique and descriptive for someone to easily tell which part of code was measured.

### start
The timestamp in microseconds that marks the beginning of the measured block of code.

