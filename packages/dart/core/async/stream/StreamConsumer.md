---
title: StreamConsumer
slug: StreamConsumer-class
---

用于接收多个完整流的“sink”抽象接口。

消费者（consumer）可通过 [addStream] 接收若干个连续的流；当不再需要添加数据时，调用 [close] 方法告知该消费者完成其工作并关闭。

[Stream.pipe] 接受一个 `StreamConsumer`，并将流传给该消费者的 [addStream] 方法。当该操作完成后，它会调用 [close]，随后完成自身返回的 future。

## 实例方法

### addStream

```dart
Future addStream(Stream<S> stream)
```

消费 [stream] 中的元素。

监听 [stream]，并对每个事件执行相应处理。

返回一个 future，它会在该流添加完毕、且消费者已准备好接收新流时完成。在返回的 future 完成之前，不应再次调用 [addStream] 或 [close]。

消费者可以在出现错误后停止监听该流，也可以消费所有错误、只在遇到完成事件时才停止，还可以在接收方不再需要后续事件时提前取消。

如果消费者因某个阻止其继续运行的错误而停止监听，它可以在返回的 future 中报告该错误；否则，future 将直接以 `null` 完成。

### close

```dart
Future close()
```

告知消费者不会再添加更多的流。

这使得消费者可以完成剩余的工作，并释放不再需要的资源。

返回一个 future，它会在消费者关闭完成时完成。如果清理过程可能失败，错误会在返回的 future 中报告，否则该 future 以 `null` 完成。
