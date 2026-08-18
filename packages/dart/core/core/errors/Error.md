---
title: Error
slug: Error-class
---

程序出现故障时抛出的错误对象。

`Error` 对象表示程序员本应避免的程序故障。

例如：以无效参数调用函数、以错误数量的参数调用函数，或在不允许调用的时机调用函数。

调用方不应期望或捕获这些错误——如果它们发生，说明程序本身有误，此时终止程序可能是最安全的应对方式。

在决定某个函数应该抛出错误时，应清楚描述触发该错误的条件，且这些条件应当是可检测和可预测的，以便使用该函数的程序员能够避免触发错误。

这类描述通常使用"必须"或"不能"之类的措辞来说明条件；如果你在某个函数的文档中看到类似措辞，那么不满足该要求极有可能导致抛出错误。

示例（来自 [String.contains]）：

```plaintext
`startIndex` must not be negative or greater than `length`.
```

在这种情况下，如果 `startIndex` 为负数或过大，就会抛出错误。

如果在调用函数之前无法检测这些条件，被调用的函数就不应抛出 `Error`。它仍然可以抛出异常，但调用方必须捕获抛出的值，这实际上使其成为一种替代结果而非错误。在这种情况下，我们认为抛出的对象是一个_异常_（exception）而非错误。抛出的对象可以选择实现 [Exception] 接口，以表明它代表一种异常但非错误的情况，但实现 [Exception] 除了作为文档说明外没有其他效果。

在 Dart 中，所有非 `null` 值都可以被抛出。_继承自_ `Error` 类的对象会被特殊处理：它们首次被抛出时，抛出点的堆栈跟踪会被记录并存储在该错误对象中，可以通过 [stackTrace] 获取器获取。仅仅实现了 `Error` 接口而未继承它的错误对象，不会自动存储堆栈跟踪。

错误对象也用于表示系统级故障，例如栈溢出或内存不足的情况，这类情况同样不应由用户捕获或处理。

由于错误对象并非为了被捕获而创建，子类无需刻意区分各种错误。相反，创建子类是为了便于生成一组带有统一错误消息的相关错误。例如，如果 [String.contains] 方法的 `startIndex` 不在 `0..length` 范围内，它会使用 [RangeError]，可以通过 `RangeError.range(startIndex, 0, length)` 轻松创建。捕获 [Error] 的特定子类并非其设计初衷，除测试自己的代码外不应这样做。

## 静态方法

### safeToString

```dart
String safeToString(Object? object)
```

安全地将值转换为 [String] 描述。

此转换保证不会抛出异常，因此除特定已知且可信的类型外，不会使用对象的 toString 方法。

### throwWithStackTrace

```dart
Never throwWithStackTrace(Object error, StackTrace stackTrace)
```

抛出 [error]，并关联堆栈跟踪 [stackTrace]。

其行为类似于 `throw error`，就好像在 `throw` 发生时，[当前堆栈跟踪][StackTrace.current] 就是 [stackTrace]。

与 `throw` 一样，如果 [error] 继承自 [Error] 且此前从未被抛出过，其 [Error.stackTrace] 属性会被设置为 [stackTrace]。

此函数不保证保留 [stackTrace] 的对象标识。被 `try`/`catch` 捕获的该错误的 [StackTrace] 对象，或被设置为 [error] 的 [Error.stackTrace] 的对象，可能与作为参数提供的 [stackTrace] 对象不是同一个，但根据 [StackTrace.toString] 的结果，其内容会相同。

## 实例属性

### stackTrace

no setter
此错误首次被抛出时的堆栈跟踪。

_继承自_ `Error` 的类，在首次被 `throw` 表达式抛出时，会自动填充堆栈跟踪。
