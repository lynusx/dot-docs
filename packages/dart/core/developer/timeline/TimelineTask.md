---
title: TimelineTask
slug: TimelineTask-class
---

An asynchronous task on the timeline. An asynchronous task can have many (nested) synchronous operations. Synchronous operations can live longer than the current isolate event. To pass a [TimelineTask] to another isolate, you must first call [pass] to get the task id and then construct a new [TimelineTask] in the other isolate.

## 构造函数

### new

```dart
TimelineTask({TimelineTask? parent, String? filterKey})
```

Create a task. The task ID will be set by the system.

If [parent] is provided, the parent's task ID is provided as argument 'parentId' when [start] is called. In DevTools, this argument will result in this [TimelineTask] being linked to the [parent] [TimelineTask].

If [filterKey] is provided, a property named `filterKey` will be inserted into the arguments of each event associated with this task. The `filterKey` will be set to the value of [filterKey].

### withTaskId

```dart
TimelineTask.withTaskId(int taskId, {String? filterKey})
```

Create a task with an explicit [taskId]. This is useful if you are passing a task from one isolate to another.

Important note: only provide task IDs which have been obtained as a result of invoking [TimelineTask.pass]. Specifying a custom ID can lead to ID collisions, resulting in incorrect rendering of timeline events.

If [filterKey] is provided, a property named `filterKey` will be inserted into the arguments of each event associated with this task. The `filterKey` will be set to the value of [filterKey].

## 实例方法

### finish

```dart
void finish({Map? arguments})
```

Finish the last synchronous operation that was started. Optionally takes a [Map] of [arguments].

### instant

```dart
void instant(String name, {Map? arguments})
```

Emit an instant event for this task. Optionally takes a [Map] of [arguments].

### pass

```dart
int pass()
```

Retrieve the [TimelineTask]'s task id. Will throw an exception if the stack is not empty.

### start

```dart
void start(String name, {Map? arguments})
```

Start a synchronous operation within this task named [name]. Optionally takes a [Map] of [arguments].

