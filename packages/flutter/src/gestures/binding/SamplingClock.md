---
title: SamplingClock
slug: SamplingClock-class
---

Class that implements clock used for sampling.

## 实例方法

### now

```dart
DateTime now()
```

Returns current time.

### stopwatch

```dart
Stopwatch stopwatch()
```

Returns a new stopwatch that uses the current time as reported by `this`.

See also:

- [GestureBinding.debugSamplingClock], which is used in tests and debug builds to observe [FakeAsync].

