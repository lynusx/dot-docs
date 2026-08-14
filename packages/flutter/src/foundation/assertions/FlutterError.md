---
title: FlutterError
slug: FlutterError-class
---

用于报告 Flutter 特有的断言失败和契约违反的错误类。

另请参阅：

- <https://docs.flutter.dev/testing/errors>，关于 Flutter 中错误处理的更多信息。

## 构造函数

### new

```dart
FlutterError(String message)
```

从字符串创建一条错误消息。

该消息可以包含换行符。第一行应当是对错误的简明描述，例如 "Incorrect GlobalKey usage" 或 "setState() or markNeedsBuild() called during build"。后续行应包含大量补充信息，最好足以帮助开发出正确的解决方案。

在某些情况下，当 [FlutterError] 报告给用户时，只会包含第一行。例如，Flutter 在运行时通常只会完整报告第一个异常，后续错误则只显示第一行。

错误信息中的每个句子都应正确使用标点（即错误消息应以句号结尾）。

此构造函数依赖于 [FlutterError.fromParts] 构造函数。第一行会被隐式包装成一个 [ErrorSummary]，后续行会被隐式包装成 [ErrorDescription]。如需提供更多细节，例如使用 [ErrorHint] 或其他 [DiagnosticsNode]，可以考虑使用 [FlutterError.fromParts] 构造函数。

### fromParts

```dart
FlutterError.fromParts(List<DiagnosticsNode> diagnostics)
```

从一组 [DiagnosticsNode] 创建一条错误消息。

按照惯例，列表中应当有且仅有一个 [ErrorSummary]，并且它应当是第一个条目。

其他条目通常是 [ErrorDescription]（用于对该错误始终适用的内容）和 [ErrorHint]（用于有时有用、但不一定始终适用的内容）。也可以使用其他 [DiagnosticsNode] 子类，例如 [DiagnosticsStackTrace]。

在调试构建（debug build）中使用 [ErrorSummary]、[ErrorDescription] 和 [ErrorHint] 时，插入到这些类构造函数 `message` 参数中的值会被展开并放入这些对象的 [DiagnosticsProperty.value] 属性（类型为 [List<Object>]）。这使得 IDE 可以检查插入到错误消息中的值。

另一种方式是，将某个特定的 [Diagnosticable] 对象纳入错误消息，让该对象详细描述自身（参见 [DiagnosticsNode.toStringDeep]），此时可以考虑对该对象调用 [Diagnosticable.toDiagnosticsNode]，并将其结果作为传给此构造函数的值之一。

{@tool snippet}
在此示例中，如果不满足某些条件，会在调试模式下抛出一个错误。错误消息中包含了对一个实现了 [Diagnosticable] 接口的对象 `draconis` 的描述。

```dart
void controlDraconis() {
  assert(() {
    if (!draconisAlive || !draconisAmulet) {
      throw FlutterError.fromParts(<DiagnosticsNode>[
        ErrorSummary('Cannot control Draconis in current state.'),
        ErrorDescription('Draconis can only be controlled while alive and while the amulet is wielded.'),
        if (!draconisAlive)
          ErrorHint('Draconis is currently not alive.'),
        if (!draconisAmulet)
          ErrorHint('The Amulet of Draconis is currently not wielded.'),
        draconis.toDiagnosticsNode(name: 'Draconis'),
      ]);
    }
    return true;
  }());
  // ...
}
```

{@end-tool}

## 静态属性

### demangleStackTrace

在尝试解析 [StackTrace] 之前，由 Flutter 框架调用。

某些 [StackTrace] 实现的 [toString] 格式与框架预期的不同，例如来自 `package:stack_trace` 的实现。为了确保仍然能够解析和过滤这些被"混淆（mangled）"的 [StackTrace]，框架会先调用此函数对其进行"解混淆（demangle）"。

在任何可能向框架传播非常规堆栈跟踪的环境中，都应设置此项。否则，默认行为是假定所有堆栈跟踪都是 Dart 通常生成的格式。

以下示例通过将 `package:stack_trace` 的跟踪转换为 VM 跟踪（框架能够解析的格式）来对其进行解混淆：

```dart
FlutterError.demangleStackTrace = (StackTrace stack) {
  // Trace and Chain are classes in package:stack_trace
  if (stack is Trace) {
    return stack.vmTrace;
  }
  if (stack is Chain) {
    return stack.toTrace().vmTrace;
  }
  return stack;
};
```

### onError

每当 Flutter 框架捕获到一个错误时被调用。

默认行为是调用 [presentError]。

你可以将此设置为自己的函数，以覆盖默认行为。例如，可以把所有错误上报到自己的服务器。建议在自定义错误处理程序中同时调用 [presentError]，以便在控制台中也能看到日志。

如果错误处理程序抛出异常，该异常不会被 Flutter 框架捕获。

将此项设置为 null 可以静默捕获并忽略错误，但不建议这样做。

不要直接调用 [onError]，而应调用 [reportError]，它会在 [onError] 非空时转发调用给它。

另请参阅：

- <https://docs.flutter.dev/testing/errors>，关于 Flutter 中错误处理的更多信息。

### presentError

每当 Flutter 框架想要向用户呈现一个错误时被调用。

默认行为是调用 [dumpErrorToConsole]。

插件可以覆盖错误向用户呈现的方式。例如，结构化错误服务扩展（structured errors service extension）在启用时会设置自己的方法。如果你想改变 Flutter 对错误的响应方式，应改用 [onError]。

### wrapWidth

[dumpErrorToConsole] 换行时所依据的宽度。

这可用于确保字符串不会超出换行的长度，例如在消息中放置 ASCII 图形时。

## 静态方法

### addDefaultStackFilter

```dart
void addDefaultStackFilter(StackFilter filter)
```

向 [defaultStackFilter] 添加一个堆栈过滤函数。

例如，框架会添加一些常见的元素构建模式，以省略堆栈跟踪中的树遍历模式。

已添加的过滤器按添加顺序进行检查。第一个匹配的过滤器生效，后续过滤器不再检查。

### defaultStackFilter

```dart
Iterable<String> defaultStackFilter(Iterable<String> frames)
```

通过省略与 Dart 内部实现相对应的堆栈帧，将堆栈转换为更易读的字符串。

如果 [FlutterErrorDetails] 对象没有设置 [FlutterErrorDetails.stackFilter] 回调，这就是 [dumpErrorToConsole] 使用的默认过滤器。

此函数期望其输入采用 [StackTrace.toString()] 所使用的格式。此函数的输出与该格式类似，但帧编号不会是连续的（部分帧被省略），最后一行可能是说明性文字而不是堆栈帧。

### dumpErrorToConsole

```dart
void dumpErrorToConsole(
  FlutterErrorDetails details, {
  bool forceReport = false,
})
```

将给定的异常详情打印到控制台。

第一次调用此方法时，会使用 [debugPrint] 向控制台输出一条非常详细的消息。

后续调用只会输出异常的第一行，除非将 `forceReport` 设置为 true（此时会输出详细消息）。

调用 [resetErrorCount] 可以使此方法恢复到从未被调用过的状态（这样下一条消息又会是详细的）。

[onError] 处理程序的默认行为就是调用此函数。

### reportError

```dart
void reportError(FlutterErrorDetails details)
```

用给定的详情调用 [onError]，除非它为 null。

{@tool snippet}
在 `catch` 块中调用此方法时，建议给包含该 `catch` 块的方法加上 `@pragma('vm:notify-debugger-on-exception')` 注解，以便让已连接的调试器将该异常视为未处理异常。这样一来，调试器就可以直接在异常最初抛出的源码位置中断，而不是执行 `catch` 块。

```dart
@pragma('vm:notify-debugger-on-exception')
void doSomething() {
  try {
    methodThatMayThrow();
  } catch (exception, stack) {
    FlutterError.reportError(FlutterErrorDetails(
      exception: exception,
      stack: stack,
      library: 'example library',
      context: ErrorDescription('while doing something'),
    ));
  }
}
```

{@end-tool}

### resetErrorCount

```dart
void resetErrorCount()
```

重置 [dumpErrorToConsole] 用来决定显示完整错误消息还是简略错误消息的计数器。

调用此方法后，下一条错误消息将完整显示。

## 实例属性

### diagnostics

与此错误相关联的信息，以结构化形式表示。

第一个节点通常是一个 [ErrorSummary]，给出问题的简短描述，适合用于错误索引、日志等。

后续节点应给出该错误特有的信息。通常这些是 [ErrorDescription] 或 [ErrorHint]，但也可以是其他对象。例如，与定时器相关的错误可以使用 [DiagnosticsStackTrace] 类包含该定时器被调度时的堆栈跟踪。

### message

override
no setter
与此错误相关联的消息。

它是通过序列化 [diagnostics] 生成的。
