---
title: ChannelBuffers
slug: ChannelBuffers-class
---

这是插件在引擎侧发送消息，到框架侧对应插件代码之间的缓冲与分发机制。

某个通道的消息会被一直保存，直到通过 [setListener] 为该通道提供了监听器。每个通道最多只能配置一个监听器。

通常，一旦在 Flutter 框架中的 [BinaryMessenger] 上设置了回调，这些缓冲区就会被清空。（参阅 [setListener]。）

## 通道命名

按照惯例，通道通常以反向 DNS 前缀加斜杠，再加上特定领域的名称来命名。例如，`com.example/demo`。

通道名不能包含 U+0000 空字符，因为它们要经过使用空终止字符串的 API 传递。

## 缓冲区容量与溢出

每个通道都有一个有限的缓冲区容量，如果超出容量，消息将按照先进先出（FIFO）的方式被删除。

默认情况下，每个通道的缓冲区只存储一条消息；当消息溢出时，调试模式下控制台会打印一条消息。该消息内容类似如下：

> A message on the com.example channel was discarded before it could be > handled. > This happens when a plugin sends messages to the framework side before the > framework has had an opportunity to register a listener. See the > ChannelBuffers API documentation for details on how to configure the channel > to expect more messages, or to expect messages to get discarded: > https://api.flutter.dev/flutter/dart-ui/ChannelBuffers-class.html

任何缓冲区大小都存在取舍，应根据通道的具体语义选择合适的大小。插件可以通过下文所述的控制通道发送消息来修改该大小。

大小为 0 适用于那些在引擎和框架就绪之前发送的消息应当被忽略的通道。例如，一个每当辐射传感器检测到电离事件就通知框架的插件，可能会把大小设为零，因为过去的电离事件通常不重要，只有即时读数才值得关注。

大小为 1 适用于电平触发型插件。例如，一个持续通知框架当前压力传感器数值的插件，可能会将大小保留为 1（默认值），并持续发送消息；一旦该插件的框架侧向通道注册，就会立即收到最新数值，而更早的消息会被丢弃。

大小大于 1 适用于每条消息都很重要的插件。例如，一个自身向另一个已缓冲事件的系统注册、并立即转发所有先前已缓冲事件的插件，通常希望避免任何消息被丢弃。在这类场景中，选择一个能避免溢出的大小非常重要，同时也要考虑框架侧可能永远无法完全初始化的情况（例如用户启动应用后很快又终止了它，使得插件的平台侧有时间运行，但框架侧却没有）。

## 控制通道

插件可以通过向控制通道 `dev.flutter/channel-buffers`（参阅 [kControlChannelName]）发送消息，来配置其通道的缓冲区。

可以向该控制通道发送两种消息，分别用于调整缓冲区大小和禁用溢出警告。这些消息的详情参阅 [handleMessage]。

## 构造函数

### new

```dart
ChannelBuffers()
```

为平台消息创建一个缓冲池。

通常不需要创建此类的实例；引擎实际使用的是全局的 [channelBuffers] 实例。

## 静态属性

### kControlChannelName

插件用来与通道缓冲系统通信的通道名称。

这些消息由 [handleMessage] 处理。

### kDefaultBufferSize

通道缓冲区默认存储的消息数量。

## 实例方法

### allowOverflow

```dart
void allowOverflow(String name, bool allowed)
```

切换该通道在因溢出丢弃消息时是否显示警告信息。

这一般由特定平台的插件代码调用（通过控制通道间接调用），而非由框架侧代码调用。参阅 [handleMessage]。

从框架代码调用此方法是多余的，因为框架代码一旦能够运行，就可以直接订阅相应通道，因此不会再有消息需要溢出。

此方法在 release 构建中无效。

### clearListener

```dart
void clearListener(String name)
```

清除指定通道的监听器。

没有监听器时，该通道上的消息会被排队，最多排到 [kDefaultBufferSize]（或通过控制通道配置的大小），之后按先进先出的方式丢弃。

### drain

```dart
Future<void> drain(String name, DrainChannelCallback callback)
```

已弃用。请改用 [setListener]。

移除并处理指定通道中所有已存储的消息。

应在通道准备好处理消息时调用此方法（即框架中设置好消息处理程序时）。

消息通过调用给定的 `callback` 来处理，每条消息都在各自独立的微任务中处理。

### handleMessage

```dart
void handleMessage(ByteData data)
```

处理一条控制消息。

此方法用于供平台消息分发器调用，将插件发来的消息转发到 [kControlChannelName] 通道。

消息使用 [StandardMethodCodec] 格式。支持两种方法：`resize` 和 `overflow`。`resize` 方法用于改变缓冲区大小，`overflow` 方法用于控制是否预期会发生溢出。

## `resize`

`resize` 方法的参数是一个包含两个值的列表：第一个是通道名（一个长度小于 254 字节、且不包含任何空字节的 UTF-8 字符串），第二个是允许的通道缓冲区大小（一个介于 0 到 2147483647 之间的整数）。

收到该消息后，通道的缓冲区会被调整大小。如有必要，消息会被静默丢弃，以确保缓冲区不超过指定大小。

由于历史原因，该消息也可以使用一种自定义格式发送：一个 UTF-8 编码的字符串，由三部分组成，各部分之间用 U+000D 回车符（CR）分隔，这三部分分别是字符串 `resize`、通道名字符串，以及新通道缓冲区大小的十进制字符串。例如：`resize\rchannel\r1`

## `overflow`

`overflow` 方法的参数是一个包含两个值的列表：第一个是通道名（一个长度小于 254 字节、且不包含任何空字节的 UTF-8 字符串），第二个是一个布尔值，为 `true` 表示预期会发生溢出，为 `false` 则表示不预期。

此方法会在调试模式下为该通道设置一个标志位，release 模式下该消息会被静默忽略。该标志位表示此通道上是否预期会发生溢出：标志位置位时，消息会被静默丢弃；标志位清除（默认状态）时，该通道上一旦发生溢出，就会在控制台打印一条消息，警告有消息丢失。

### push

```dart
void push(
  String name,
  ByteData? data,
  PlatformMessageResponseCallback callback,
)
```

将一条消息（`data`）添加到指定名称的通道缓冲区（`name`）。

`callback` 参数是一个闭包，调用时会把消息发回给插件。

如果消息使通道溢出，且该通道未配置为预期溢出，那么在调试模式下控制台会打印一条警告消息。

通道名不能包含 U+0000 空字符，因为它要经过使用空终止字符串的 API 传递。

### resize

```dart
void resize(String name, int newSize)
```

改变与给定通道关联的队列容量。

如果 newSize 小于队列的当前长度，可能会导致消息被丢弃。

这一般由特定平台的插件代码调用（通过控制通道间接调用），而非由框架侧代码调用。参阅 [handleMessage]。

从框架代码调用此方法是多余的，因为框架代码一旦能够运行，就可以直接订阅相应通道，因此不需要任何缓冲。

### setListener

```dart
void setListener(String name, ChannelCallback callback)
```

设置指定通道的监听器。

有监听器时，消息会被立即发送。

每个通道一次最多只能设置一个监听器。在已有监听器的通道上设置新的监听器，会清除之前的监听器。

回调在各自独立的栈帧中被调用，并使用注册该回调时所处的 zone。

## 排空

如果在添加监听器之前已有消息排队，这些消息会在此方法返回后异步排空。

每条消息都在各自独立的微任务中处理。队列排空期间插件无法再排队新消息，但处理程序自身排队的微任务会在处理下一条消息之前完成。

如果监听器被移除，排空过程也会随之停止。
