---
title: async
slug: async-library
---

支持异步编程，提供 Future 和 Stream 等类。

[Future] 和 [Stream] 是 Dart 中异步编程的基本构建模块。语言本身通过 `async` 和 `async*` 函数直接支持它们，并且所有库都可以通过 `dart:core` 库使用它们。

此库提供了更多用于创建、消费和转换 Future 与 Stream 的工具，并可直接访问其他异步原语，例如[计时器][Timer]、[微任务][scheduleMicrotask]和 [Zone][Zone]。

要在代码中使用此库：

```dart
import 'dart:async';
```

## Future

一个 Future 对象表示一个计算过程，其返回值可能尚不可用。当该计算在未来某个时刻完成时，Future 会返回该计算的结果。Future 常用于通过其他线程或 Isolate 实现的 API（例如 `dart:io` 的异步 I/O 操作，或 `dart:html` 的 HTTP 请求）。

Dart 库中的许多方法在执行任务时都会返回 `Future`。例如，将 `HttpServer` 绑定到主机和端口时，`bind()` 方法会返回一个 Future。

```dart import:io
 HttpServer.bind('127.0.0.1', 4444)
     .then((server) => print('${server.isBroadcast}'))
     .catchError(print);
```

[Future.then] 用于注册一个回调函数，当 Future 的操作（本例中即 `bind()` 方法）成功完成时，该回调函数就会运行。该操作返回的值会被传入回调函数。在本例中，`bind()` 方法返回 HttpServer 对象，回调函数打印该对象的某个属性。[Future.catchError] 用于注册一个回调函数，当 Future 内部发生错误时运行该回调。

## Stream

Stream 提供了一个异步的数据序列。数据序列的例子包括鼠标点击这样的单个事件，或是像文件内容那样的连续大数据块，例如多个字节列表，例如鼠标点击，以及从文件中读取的字节列表流。以下示例打开一个文件进行读取。[Stream.listen] 用于注册回调函数，每当有更多数据可用、发生错误或流结束时，都会运行这些回调函数。[Stream] 上还提供了更多功能，通过调用 [Stream.listen] 获取实际数据来实现。

```dart import:io import:convert
Stream<List<int>> stream = File('quotes.txt').openRead();
stream.transform(utf8.decoder).forEach(print);
```

该 Stream 会发出一个字节列表序列。程序必须以某种方式处理这些字节列表。这里的代码使用 UTF-8 解码器（由 `dart:convert` 库提供）将字节序列转换为 Dart 字符串序列。

Stream 的另一个常见用途是处理 Web 应用中用户产生的事件：以下代码监听按钮上的鼠标点击事件。

```dart import:html
querySelector('#myButton')!.onClick.forEach((_) => print('Click.'));
```

## 其他资源

- [库导览中的 dart:async 部分][asynchronous-programming]：异步编程的简要概述。

- [使用基于 Future 的 API][futures-tutorial]：深入了解 Future，以及如何用它编写异步 Dart 代码。

- [Future 与错误处理][futures-error-handling]：关于使用 Future 时处理错误和异常，你想知道的一切。

- [事件循环与 Dart](https://dart.dev/articles/event-loop/)：了解 Dart 如何处理事件队列和微任务队列，从而编写出更优质、更少意外的异步代码。

- [test 包：异步测试][test-readme]：如何测试异步代码。

[asynchronous-programming]: https://dart.dev/guides/libraries/library-tour#dartasync---asynchronous-programming [futures-tutorial]: https://dart.dev/codelabs/async-await [futures-error-handling]: https://dart.dev/guides/libraries/futures-error-handling [test-readme]: https://pub.dev/packages/test

{@category Core}
