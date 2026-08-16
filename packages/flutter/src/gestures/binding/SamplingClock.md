---
title: SamplingClock
slug: SamplingClock-class
---

实现用于采样的时钟的类。

## 实例方法

### now

```dart
DateTime now()
```

返回当前时间。

### stopwatch

```dart
Stopwatch stopwatch()
```

返回一个新的秒表，该秒表使用 `this` 所报告的当前时间。

另请参阅：

- [GestureBinding.debugSamplingClock]，在测试和调试构建中用于观察 [FakeAsync]。
