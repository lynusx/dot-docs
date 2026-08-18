---
title: Stopwatch
slug: Stopwatch-class
---

运行期间用于计时的秒表。

秒表处于运行或停止两种状态之一，用于测量秒表运行期间经过的时间。

秒表刚创建时处于停止状态，且未测量任何经过的时间。

可以使用 [elapsed]、[elapsedMilliseconds]、[elapsedMicroseconds] 或 [elapsedTicks] 以不同格式获取经过的时间。

调用 [start] 即可启动秒表。

示例：

```dart
final stopwatch = Stopwatch();
print(stopwatch.elapsedMilliseconds); // 0
print(stopwatch.isRunning); // false
stopwatch.start();
print(stopwatch.isRunning); // true
```

使用 [stop] 停止或暂停秒表。若只是临时暂停，之后可用 [start] 继续计时。

```
stopwatch.stop();
print(stopwatch.isRunning); // false
Duration elapsed = stopwatch.elapsed;
await Future.delayed(const Duration(seconds: 1));
assert(stopwatch.elapsed == elapsed); // 没有测量到经过的时间。
stopwatch.start(); // 继续计时。
```

[reset] 方法会将经过的时间重置为零，无论秒表处于运行还是停止状态都可以调用，且不会改变其运行状态。

```
// 做一些工作。
stopwatch.stop();
print(stopwatch.elapsedMilliseconds); // 很可能 > 0。
stopwatch.reset();
print(stopwatch.elapsedMilliseconds); // 0
```

## 构造函数

### new

```dart
Stopwatch()
```

创建一个处于停止状态、经过计数为零的 [Stopwatch]。

以下示例展示了如何在分配后立即启动 [Stopwatch]。

```dart
final stopwatch = Stopwatch()..start();
```

## 实例属性

### elapsed

no setter
将 [elapsedTicks] 计数转换为 [Duration]。

### elapsedMicroseconds

no setter
将 [elapsedTicks] 计数转换为微秒。

### elapsedMilliseconds

no setter
将 [elapsedTicks] 计数转换为毫秒。

### elapsedTicks

no setter
[Stopwatch] 运行期间，自调用 [start] 起经过的时钟滴答（tick）数。

即调用 [start] 与调用 [stop] 之间经过的时钟滴答数。

如果 [Stopwatch] 从未启动过，则为 0。

经过的时钟滴答数每秒按 [frequency] 递增。

### frequency

no setter
经过计数器的频率，单位为 Hz。

### isRunning

no setter
[Stopwatch] 当前是否正在运行。

## 实例方法

### reset

```dart
void reset()
```

将 [elapsed] 计数重置为零。

此方法不会停止或启动 [Stopwatch]。

### start

```dart
void start()
```

启动 [Stopwatch]。

[elapsed] 计数单调递增。如果 [Stopwatch] 已停止，再次调用 start 会重新启动它，但不会重置 [elapsed] 计数。

如果 [Stopwatch] 当前正在运行，调用 start 不会产生任何效果。

### stop

```dart
void stop()
```

停止 [Stopwatch]。

调用此方法后，[elapsedTicks] 计数将停止增长。如果 [Stopwatch] 当前未在运行，调用此方法不会产生任何效果。
