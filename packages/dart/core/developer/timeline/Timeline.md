---
title: Timeline
slug: Timeline-class
---

向时间线添加内容。

[Timeline] 的方法用于向时间线添加同步事件。以 Chrome 追踪格式生成时间线时，使用 [Timeline] 会生成 "Complete" 事件。可以显式使用 [Timeline] 的 [startSync] 和 [finishSync]，也可以通过将闭包包装进 [timeSync] 来隐式使用。例如：

```dart
Timeline.startSync("Doing Something");
doSomething();
Timeline.finishSync();
```

或者：

```dart
Timeline.timeSync("Doing Something", () {
  doSomething();
});
```

## 静态属性

### now

无设置器
时间线所使用时钟的当前时间戳。单位为微秒。

在 Dart VM 上运行时，使用与嵌入 API 的 `Dart_TimelineGetMicros` 相同的单调时钟。

## 静态方法

### finishSync

```dart
void finishSync()
```

结束最近一次启动的同步操作。

### instantSync

```dart
void instantSync(String name, {Map? arguments})
```

发出一个瞬时事件。

### startSync

```dart
void startSync(String name, {Map? arguments, Flow? flow})
```

启动一个标记为 [name] 的同步操作。可选地接受一个 [arguments] [Map]。此切片也可以选择与一个 [Flow] 事件关联。此操作必须在返回事件队列之前结束。

### timeSync

```dart
T timeSync(
  String name,
  TimelineSyncFunction<T> function, {
  Map? arguments,
  Flow? flow,
})
```

用于为同步函数 [function] 计时的实用方法。内部会通过 [startSync] 和 [finishSync] 包裹调用 [function]。
