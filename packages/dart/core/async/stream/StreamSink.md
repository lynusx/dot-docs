---
title: StreamSink
slug: StreamSink-class
---

一个既能同步、也能异步接收流事件的对象。

[StreamSink] 结合了 [StreamConsumer] 和 [EventSink] 的方法。

在调用 [addStream] 期间，不能使用 [EventSink] 的方法。一旦 [addStream] 返回的 [Future] 以某个值完成，就可以再次使用 [EventSink] 的方法。

如果在调用任一 [EventSink] 方法之后调用 [addStream]，该调用会被延迟，直到底层系统消费完由 [EventSink] 方法添加的数据。

使用 [EventSink] 方法时，可通过 [done] [Future] 捕获任何错误。

调用 [close] 时，会返回 [done] [Future]。

## 实例属性

### done

no setter
返回一个 future，它会在 [StreamSink] 结束时完成。

如果 `StreamSink` 出现错误而失败（可能是响应通过 [add]、[addError] 或 [close] 添加的事件），[done] future 会以该错误完成。

否则，返回的 future 会在以下任一情况发生时完成：

- 所有事件均已处理完毕，且该 sink 已关闭；或者
- 该 sink 因其他原因（例如某个流订阅被取消）而停止处理更多事件。

## 实例方法

### close

```dart
Future close()
```

告知该流 sink 不会再添加更多的流。

这使得该流 sink 可以完成剩余的工作，并释放不再需要的资源。

返回一个 future，它会在该流 sink 关闭完成时完成。如果清理过程可能失败，错误会在返回的 future 中报告，否则该 future 以 `null` 完成。

返回的 future 与 [done] 是同一个 future。

该流 sink 可能会在调用 [close] 方法之前就已关闭，原因可能是出现了错误，也可能是它自身正在为某个已停止监听的对象提供事件。在这种情况下，[done] future 会先完成，此后再调用 `close` 方法时，会直接返回该 `done` future。

此方法统一了 [StreamConsumer.close] 和 [EventSink.close]，二者都用于将对象标记为不再期望接收任何事件。
