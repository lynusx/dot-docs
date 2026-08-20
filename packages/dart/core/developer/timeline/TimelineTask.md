---
title: TimelineTask
slug: TimelineTask-class
---

时间线上的一个异步任务。一个异步任务可以拥有多个（嵌套的）同步操作。同步操作的存活时间可以长于当前的 isolate 事件。要将一个 [TimelineTask] 传递给另一个 isolate，必须先调用 [pass] 获取任务 ID，然后在另一个 isolate 中构造一个新的 [TimelineTask]。

## 构造函数

### new

```dart
TimelineTask({TimelineTask? parent, String? filterKey})
```

创建一个任务。任务 ID 将由系统设置。

如果提供了 [parent]，则调用 [start] 时会将父任务的任务 ID 作为参数 "parentId" 传入。在 DevTools 中，此参数会使该 [TimelineTask] 与其 [parent] [TimelineTask] 关联起来。

如果提供了 [filterKey]，则与此任务关联的每个事件的参数中都会插入一个名为 `filterKey` 的属性。`filterKey` 的值将被设为 [filterKey] 的值。

### withTaskId

```dart
TimelineTask.withTaskId(int taskId, {String? filterKey})
```

使用显式指定的 [taskId] 创建一个任务。当需要将某个任务从一个 isolate 传递到另一个 isolate 时，这很有用。

重要提示：只应提供通过调用 [TimelineTask.pass] 获得的任务 ID。指定自定义 ID 可能导致 ID 冲突，从而使时间线事件的渲染出现错误。

如果提供了 [filterKey]，则与此任务关联的每个事件的参数中都会插入一个名为 `filterKey` 的属性。`filterKey` 的值将被设为 [filterKey] 的值。

## 实例方法

### finish

```dart
void finish({Map? arguments})
```

结束最近一次启动的同步操作。可选地接受一个 [arguments] [Map]。

### instant

```dart
void instant(String name, {Map? arguments})
```

为此任务发出一个瞬时事件。可选地接受一个 [arguments] [Map]。

### pass

```dart
int pass()
```

获取此 [TimelineTask] 的任务 ID。如果堆栈不为空，将抛出异常。

### start

```dart
void start(String name, {Map? arguments})
```

在此任务中启动一个名为 [name] 的同步操作。可选地接受一个 [arguments] [Map]。
