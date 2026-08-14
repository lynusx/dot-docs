---
title: AggregatedTimedBlock
slug: AggregatedTimedBlock-class
---

聚合多个共享同一 [name] 的 [TimedBlock] 对象。

同一段代码块在一帧内被多次执行是很常见的情况。将多次执行合并起来，报告该代码块所占用的总时长，会很有用。

## 构造函数

### new

```dart
const AggregatedTimedBlock({
  required String name,
  required double duration,
  required int count,
})
```

根据 [name] 和 [duration] 创建一个计时代码块。

[name] 应具有足够的唯一性和描述性，以便他人能轻松分辨测量的是代码的哪个部分。

## 实例属性

### count

被聚合的 [TimedBlock] 对象数量。

### duration

被聚合的代码块中，各 [TimedBlock.duration] 值的总和。

### name

被测量代码块的可读标签。

此字段应具有足够的唯一性和描述性，以便他人能轻松分辨测量的是代码的哪个部分。
