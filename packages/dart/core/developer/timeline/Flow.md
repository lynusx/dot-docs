---
title: Flow
slug: Flow-class
---

用于表示 Flow 事件的类。

[Flow] 对象用于在时间线切片之间串联流事件，例如与下方 [Timeline] 类一起创建的切片。添加 [Flow] 对象会使 Chrome 追踪查看器在切片之间绘制箭头。这些箭头始于被传入 [Flow.begin] 对象的 [Timeline] 事件，经过被传入 [Flow.step] 对象的 [Timeline] 事件，最终止于被传入 [Flow.end] 对象的 [Timeline] 事件，且这些事件都拥有相同的 [Flow.id]。例如：

```dart
var flow = Flow.begin();
Timeline.timeSync('flow_test', () {
  doSomething();
}, flow: flow);

Timeline.timeSync('flow_test', () {
  doSomething();
}, flow: Flow.step(flow.id));

Timeline.timeSync('flow_test', () {
  doSomething();
}, flow: Flow.end(flow.id));
```

## 静态方法

### begin

```dart
Flow begin({int? id})
```

一个 "begin" Flow 事件。

传给 [Timeline] 方法时，会生成一个 "begin" Flow 事件。如果未提供 [id]，将生成一个不会与其他 Dart 生成的流 ID 冲突的 ID。

### end

```dart
Flow end(int id)
```

一个 "end" Flow 事件。

传给 [Timeline] 方法时，会生成一个 "end" Flow 事件。[id] 参数是必需的。它可以来自另一个 [Flow] 事件，也可以来自环境提供的某个 ID。

### step

```dart
Flow step(int id)
```

一个 "step" Flow 事件。

传给 [Timeline] 方法时，会生成一个 "step" Flow 事件。[id] 参数是必需的。它可以来自另一个 [Flow] 事件，也可以来自环境提供的某个 ID。

## 实例属性

### id

该流事件的流 ID。
