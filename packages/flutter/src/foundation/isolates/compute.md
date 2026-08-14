---
title: compute
slug: compute-function
---

```dart
Future<R> compute(
  ComputeCallback<M, R> callback,
  M message, {
  String? debugLabel,
})
```

在后台异步运行给定的 [callback]（传入提供的 [message]），并在完成后返回结果。

{@template flutter.foundation.compute.usecase}
这适用于耗时超过几毫秒、因而可能导致跳帧的操作。对于耗时最多一毫秒的任务，请考虑改用 [SchedulerBinding.scheduleTask]。
{@endtemplate}

{@youtube 560 315 https://www.youtube.com/watch?v=5AxWC49ZMzs}

{@tool snippet}
以下代码使用 [compute] 函数检查给定的整数是否为质数。

```dart
Future<bool> isPrime(int value) {
  return compute(_calculate, value);
}

bool _calculate(int value) {
  if (value == 1) {
    return false;
  }
  for (int i = 2; i < value; ++i) {
    if (value % i == 0) {
      return false;
    }
  }
  return true;
}
```

{@end-tool}

在 Web 平台上，这会在当前事件循环中运行 [callback]；在原生平台上，这会在单独的 Isolate 中运行 [callback]。

{@template flutter.foundation.compute.callback}

`callback`、传给它的 `message` 以及结果，都必须是可以跨 Isolate 传递的对象（因为它们在需要时可能会被传递性地复制）。绝大多数对象都可以跨 Isolate 传递。

有关异常情况的更多信息，以及关于发送闭包的警告说明（闭包可能会捕获超出所需的状态），请参阅 [SendPort.send]。

{@endtemplate}

在原生平台上，`await compute(fun, message)` 等价于 `await Isolate.run(() => fun(message))`。另请参阅 [Isolate.run]。

如果提供了 `debugLabel`，它会被用作执行 `callback` 的 Isolate 的名称。该 Isolate 产生的 [Timeline] 事件会关联此名称，这在分析应用性能时很有用。
