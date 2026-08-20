---
title: ZoneSpecification
slug: ZoneSpecification-class
---

一个参数对象，携带用于 [Zone.fork] 的自定义 zone 函数处理程序。

zone specification（zone 规范）是传递给 [Zone.fork] 及其底层 [ForkHandler] 自定义实现的参数对象。各个处理函数如果被设置为非空值，就会作为使用此 zone specification 创建的分支 zone 中对应 [Zone] 方法的实现。

这些处理函数与 [Zone] 上同名方法的签名相同，但会额外接收三个参数：

1. 处理函数所附加到的 zone（即 “self” zone）。这是由 [Zone.fork] 创建的 zone，该处理函数作为 zone 委托的一部分被传入。2. 一个指向父 zone 的 [ZoneDelegate]。3. 发起请求时的 “当前” zone。self zone 始终是当前 zone 的一个父 zone。

处理函数既可以停止继续传播该请求（即不调用父级处理函数），也可以转发给父 zone，并可以在转发过程中修改参数。

## 构造函数

### new

```dart
const ZoneSpecification({
  HandleUncaughtErrorHandler? handleUncaughtError,
  RunHandler? run,
  RunUnaryHandler? runUnary,
  RunBinaryHandler? runBinary,
  RegisterCallbackHandler? registerCallback,
  RegisterUnaryCallbackHandler? registerUnaryCallback,
  RegisterBinaryCallbackHandler? registerBinaryCallback,
  ErrorCallbackHandler? errorCallback,
  ScheduleMicrotaskHandler? scheduleMicrotask,
  CreateTimerHandler? createTimer,
  CreatePeriodicTimerHandler? createPeriodicTimer,
  PrintHandler? print,
  ForkHandler? fork,
})
```

用提供的处理函数创建一个 specification。

如果提供了 [handleUncaughtError]，新 zone 将成为一个新的 “错误 zone”，从而阻止错误流入其他错误 zone（参见 [Zone.errorZone]、[Zone.inSameErrorZone]）。

### from

```dart
ZoneSpecification.from(
  ZoneSpecification other, {
  HandleUncaughtErrorHandler? handleUncaughtError,
  RunHandler? run,
  RunUnaryHandler? runUnary,
  RunBinaryHandler? runBinary,
  RegisterCallbackHandler? registerCallback,
  RegisterUnaryCallbackHandler? registerUnaryCallback,
  RegisterBinaryCallbackHandler? registerBinaryCallback,
  ErrorCallbackHandler? errorCallback,
  ScheduleMicrotaskHandler? scheduleMicrotask,
  CreateTimerHandler? createTimer,
  CreatePeriodicTimerHandler? createPeriodicTimer,
  PrintHandler? print,
  ForkHandler? fork,
})
```

基于 [other] 和提供的处理函数创建一个 specification。

创建出的 zone specification 包含 [other] 的处理函数以及任何单独提供的处理函数。如果某个处理函数既通过 [other] 提供，又被单独提供，则单独提供的处理函数会覆盖 [other] 中的那一个。

## 实例属性

### createPeriodicTimer

新 zone 的自定义 [Zone.createPeriodicTimer] 实现。

### createTimer

新 zone 的自定义 [Zone.createTimer] 实现。

### errorCallback

新 zone 的自定义 [Zone.errorCallback] 实现。

### fork

新 zone 的自定义 [Zone.handleUncaughtError] 实现。

### handleUncaughtError

新 zone 的自定义 [Zone.handleUncaughtError] 实现。

### print

新 zone 的自定义 [Zone.print] 实现。

### registerBinaryCallback

新 zone 的自定义 [Zone.registerBinaryCallback] 实现。

### registerCallback

新 zone 的自定义 [Zone.registerCallback] 实现。

### registerUnaryCallback

新 zone 的自定义 [Zone.registerUnaryCallback] 实现。

### run

新 zone 的自定义 [Zone.run] 实现。

### runBinary

新 zone 的自定义 [Zone.runBinary] 实现。

### runUnary

新 zone 的自定义 [Zone.runUnary] 实现。

### scheduleMicrotask

新 zone 的自定义 [Zone.scheduleMicrotask] 实现。
