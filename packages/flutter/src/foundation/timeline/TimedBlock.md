---
title: TimedBlock
slug: TimedBlock-class
---

提供一个由 [FlutterTimeline] 计时的命名代码块的 [start]、[end] 和 [duration]。

## 构造函数

### new

```dart
const TimedBlock({
  required String name,
  required double start,
  required double end,
})
```

根据 [name]、[start] 和 [end] 创建一个计时代码块。

[name] 应具有足够的唯一性和描述性，以便他人能轻松分辨测量的是代码的哪个部分。

## 实例属性

### duration

no setter
被测量代码块的执行耗时，单位为微秒。

### end

标记被测量代码块结束的时间戳，单位为微秒。

### name

被测量代码块的可读标签。

此字段应具有足够的唯一性和描述性，以便他人能轻松分辨测量的是代码的哪个部分。

### start

标记被测量代码块开始的时间戳，单位为微秒。
