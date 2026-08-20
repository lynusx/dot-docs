---
title: Timer
slug: Timer-class
---

一个倒计时定时器，可配置为只触发一次或重复触发。

该定时器从指定的时长倒数到 0。当定时器到达 0 时，会调用指定的回调函数。使用周期性定时器可按相同的时间间隔重复倒计时。

负数时长会按 [Duration.zero] 处理。如果时长在静态上已知为 0，请考虑使用 [run]。

```dart
void main() {
  Timer(const Duration(seconds: 5), handleTimeout);
}

void handleTimeout() {  // 回调函数
  // 执行一些工作。
}
```

**注意：** 如果使用 [Timer] 的 Dart 代码被编译为 JavaScript，浏览器中可用的最小粒度为 4 毫秒。

另请参阅：

- [Stopwatch]，用于测量经过的时间。

## 构造函数

### new

```dart
Timer(Duration duration, void Function() callback)
```

创建一个新的定时器。

[callback] 函数会在给定的 [duration] 之后被调用。

示例：

```dart
final timer =
    Timer(const Duration(seconds: 5), () => print('Timer finished'));
// 5 秒后输出：“Timer finished”。
```

### periodic

```dart
Timer.periodic(Duration duration, void callback(Timer timer))
```

创建一个新的重复定时器。

[callback] 会按 [duration] 间隔重复调用，直到通过 [cancel] 函数取消为止。

具体的计时精度取决于底层定时器的实现。在 `duration * n` 的时间内，回调最多调用 `n` 次，但两次连续回调之间的间隔可能比 `duration` 更短，也可能更长。

具体来说，某个实现可能会在上一次回调结束时、上一次回调开始时、或上一次回调被安排执行的时间点之后再加上一个 `duration` 来安排下一次回调——即使实际回调被延迟了也是如此。

负数的 [duration] 会按 [Duration.zero] 处理。

示例：

```dart
var counter = 3;
Timer.periodic(const Duration(seconds: 2), (timer) {
  print(timer.tick);
  counter--;
  if (counter == 0) {
    print('Cancel timer');
    timer.cancel();
  }
});
// 输出：
// 1
// 2
// 3
// "Cancel timer"
```

## 静态方法

### run

```dart
void run(void Function() callback)
```

尽快异步运行给定的 [callback]。

此函数等价于 `new Timer(Duration.zero, callback)`。

示例：

```dart
Timer.run(() => print('timer run'));
```

## 实例属性

### isActive

无设置器（setter）
返回该定时器是否仍处于活跃状态。

对于非周期性定时器，如果回调尚未执行且定时器尚未被取消，则视为活跃。

对于周期性定时器，只要尚未被取消，就视为活跃。

### tick

无设置器（setter）
最近一次定时器事件之前经过的时长数。

该值从零开始，每次发生定时器事件时递增，因此每次回调看到的值都会比上一次更大。

如果一个时长非零的周期性定时器被延迟得太久，导致本应发生不止一次触发，那么除最后一次之外的所有过去触发都会被视为“错过”，不会为其调用回调。[tick] 计数反映的是已经过去的时长数，而不是实际发生的回调调用次数。

示例：

```dart
final stopwatch = Stopwatch()..start();
Timer.periodic(const Duration(seconds: 1), (timer) {
  print(timer.tick);
  if (timer.tick == 1) {
    while (stopwatch.elapsedMilliseconds < 4500) {
      // 不间断地再运行 3.5 秒！
      // 之后最近一次应触发的时刻是第 4 秒的触发点。
    }
  } else {
    timer.cancel();
  }
});
// 输出：
// 1
// 4
```

## 实例方法

### cancel

```dart
void cancel()
```

取消该定时器。

一旦 [Timer] 被取消，定时器就不会再调用其回调函数。允许对同一个 [Timer] 多次调用 [cancel]，多余的调用不会产生进一步的效果。

示例：

```dart
final timer =
    Timer(const Duration(seconds: 5), () => print('Timer finished'));
// 取消定时器，回调永远不会被调用。
timer.cancel();
```
