---
title: Isolate
slug: Isolate-class
---

一个独立的 Dart 执行上下文。

所有 Dart 代码都运行在某个 Isolate 中，代码只能访问同一个 Isolate 内的类和值。不同的 Isolate 之间可以通过端口发送值来通信（参阅 [ReceivePort]、[SendPort]）。

一个 `Isolate` 对象是对某个 Isolate 的引用，通常是当前 Isolate 之外的另一个 Isolate。它代表另一个 Isolate，并可用于控制该 Isolate。

生成新 Isolate 时，如果生成操作成功，发起生成的 Isolate 会收到一个代表新 Isolate 的 `Isolate` 对象。

每个 Isolate 都在自己的事件循环中运行代码，每个事件还可能在一个嵌套的微任务队列中运行更小的任务。

借助 `Isolate` 对象，其他 Isolate 可以控制它所代表的那个 Isolate 的事件循环，并检查该 Isolate，例如暂停该 Isolate，或在该 Isolate 出现未捕获错误时获取相应事件。

[controlPort] 用于标识该 Isolate，并提供对其进行控制的入口；[pauseCapability] 和 [terminateCapability] 则对部分控制操作起到访问保护作用。例如，对一个未提供 [pauseCapability] 而创建的 `Isolate` 对象调用 [pause]，不会产生任何效果。

生成操作所提供的 `Isolate` 对象，会带有控制该 Isolate 所需的控制端口和各项能力（capability）。如有需要，也可以使用 [Isolate.new] 构造函数创建缺少部分这些能力的新 Isolate 对象。

`Isolate` 对象本身不能通过 `SendPort` 发送，但控制端口和各项能力可以发送，并可用于在接收端口所在的 Isolate 中创建一个功能正常的新 `Isolate` 对象。

## 构造函数

### new

```dart
Isolate(
  SendPort controlPort, {
  Capability? pauseCapability,
  Capability? terminateCapability,
})
```

创建一个具有受限能力集合的新 [Isolate] 对象。

该端口应当是某个 Isolate 的控制端口，取自另一个 `Isolate` 对象。

这些能力应当是原始 Isolate 所拥有能力的子集。一个 Isolate 的能力仅对该 Isolate 本身有效，在其他地方不起作用，因此这些能力应当与控制端口来自同一个 Isolate。

也可用于根据通过 [SendPort] 发送过来的控制端口及任意可用能力，创建一个 [Isolate] 对象。

示例：

```dart
Isolate isolate = findSomeIsolate();
Isolate restrictedIsolate = Isolate(isolate.controlPort);
untrustedCode(restrictedIsolate);
```

此示例创建了一个新的 `Isolate` 对象，它无法用来暂停或终止该 Isolate。不受信任的代码所能做的，只是检查该 Isolate，查看未捕获的错误，或获知它何时终止。

## 静态属性

### beforeNextEvent

`ping` 和 `kill` 的参数：请求在下一个事件之前执行操作。

### current

无设置器
表示当前 Isolate 的 [Isolate] 对象。

对于使用 [current] 的代码而言，当前 Isolate 就是正在运行该代码的那个 Isolate。

该 Isolate 对象提供了检查、暂停或终止该 Isolate 所需的能力，并允许将这些能力授予其他对象。

可以暂停当前 Isolate，但如果在暂停之前 _没有_ 先把恢复它的能力传递给另一个 Isolate，那么程序必定会因此挂起。

### immediate

`ping` 和 `kill` 的参数：请求立即执行操作。

### packageConfig

无设置器
当前 Isolate 的包配置文件所在位置。

如果生成该 Isolate 时未指定包配置文件，则返回值为 `null`。

否则，返回值是一个绝对 URI，指定该 Isolate 包配置文件的位置。

包配置文件通常命名为 `package_config.json`，你可以使用 [`package:package_config`](https://pub.dev/documentation/package_config/latest/) 来读取和解析它。

### packageConfigSync

无设置器
当前 Isolate 的包配置文件所在位置。

如果生成该 Isolate 时未指定包配置文件，则返回值为 `null`。

否则，返回值是一个绝对 URI，指定该 Isolate 包配置文件的位置。

包配置文件通常命名为 `package_config.json`，你可以使用 [`package:package_config`](https://pub.dev/documentation/package_config/latest/) 来读取和解析它。

## 静态方法

### create

```dart
Isolate create({String? debugName})
```

在当前 Isolate 组中创建一个新的 Isolate。

类似于 Dart VM C API 中的 `Dart_CreateIsolateInGroup`。

该 Isolate 已创建完成，但其事件循环尚未运行。

要开始处理该 Isolate 的消息：

- 调用 [Isolate.runEventLoopSync]，在当前线程上同步启动该 Isolate 的事件循环
- 将该 Isolate 的事件循环与外部事件循环集成：注册事件回调（[Isolate.onEvent]）以将事件通知转发给外部事件循环，然后从该外部事件循环中排空待处理事件（[Isolate.handleEvent]）。

### exit

```dart
Never exit([SendPort? finalMessagePort, Object? message])
```

同步终止当前 Isolate。

此操作具有一定危险性，应谨慎使用。该 Isolate 会 _立即_ 停止运行。如果可选参数 [message] 不满足 Isolate 之间可发送内容的限制（详情参阅 [SendPort.send]），则会抛出异常。如果 [finalMessagePort] 关联的是一个通过 [spawnUri] 在当前 Isolate 组之外生成的 Isolate，同样会抛出异常。有关 Isolate 组的更多详情，请参阅 [Isolate 组](https://dart.dev/language/concurrency#performance-and-isolate-groups)。

如果调用成功，此方法不会返回。待执行的 `finally` 代码块不会被执行，控制流不会回到事件循环，已计划的异步任务将永远不会运行，甚至待处理的 Isolate 控制命令也可能被忽略。（该 Isolate 仍会向通过 [Isolate.addOnExitListener] 注册过的端口发送消息，但不会再运行任何 Dart 代码。）

如果提供了 [finalMessagePort]，且 [message] 可以通过它发送（详情参阅 [SendPort.send]），则该消息会作为当前 Isolate 的最后一个操作通过该端口发送出去。[SendPort.send] 调用返回后，该 Isolate 会立即终止。

如果该端口是原生端口 —— 即由 [ReceivePort.sendPort] 或 [RawReceivePort.sendPort] 提供的端口 —— 系统可能会比正常存活 Isolate 之间的端口通信更高效地发送这条最终消息。在这种情况下，这条最终消息的对象图会被直接重新分配给接收方 Isolate，而不需要复制。此外，接收方 Isolate 在大多数情况下能够以常量时间接收到该消息。

### pinToCurrentThread

```dart
bool pinToCurrentThread()
```

将当前 Isolate 固定到当前操作系统线程上。

一旦某个 Isolate 被固定到某个操作系统线程上，其他任何操作系统线程都无法进入该 Isolate。其他线程尝试获取对它的独占访问权限时将会失败并抛出错误。

等价于 Dart VM C API 中的 `Dart_SetCurrentThreadOwnsIsolate`。

成功时返回 `true`，否则返回 `false`（例如目标 Isolate 已经被固定到另一个线程上）。

### resolvePackageUri

```dart
Future<Uri?> resolvePackageUri(Uri packageUri)
```

将一个 `package:` URI 解析为其实际所在位置。

返回 [packageUri] 这个 `package:` URI 所指定的文件或目录的实际位置。

如果 [packageUri] 不是 `package:` URI，则原样返回。

如果 [packageUri] 是一个 `package:` URI，但当前包配置中没有该 URI 对应包名的配置，或者该 URI 无效（不以 `package:valid_package_name/` 开头），则返回 `null`，

`package:` URI 会根据包解析配置（参阅 [packageConfig]）解析为实际位置，该配置指定了如何找到 `package:` URI 所指向的文件或目录的实际位置。

`package:` URI 所对应的实际位置始终是一个非 `package:` 的 URI，通常是 `file:` URI，也可能是 `http:` URI。

程序运行的方式有可能导致源文件不可用，在这种情况下，返回的 URI 可能与实际文件或目录不对应，也可能为 `null`。

### resolvePackageUriSync

```dart
Uri? resolvePackageUriSync(Uri packageUri)
```

将一个 `package:` URI 解析为其实际所在位置。

返回 [packageUri] 这个 `package:` URI 所指定的文件或目录的实际位置。

如果 [packageUri] 不是 `package:` URI，则原样返回。

如果 [packageUri] 是一个 `package:` URI，但当前包配置中没有该 URI 对应包名的配置，或者该 URI 无效（不以 `package:valid_package_name/` 开头），则返回 `null`，

`package:` URI 会根据包解析配置（参阅 [packageConfig]）解析为实际位置，该配置指定了如何找到 `package:` URI 所指向的文件或目录的实际位置。

`package:` URI 所对应的实际位置始终是一个非 `package:` 的 URI，通常是 `file:` URI，也可能是 `http:` URI。

程序运行的方式有可能导致源文件不可用，在这种情况下，返回的 URI 可能与实际文件或目录不对应，也可能为 `null`。

### run

```dart
Future<R> run(FutureOr<R> computation(), {String? debugName})
```

在一个新的 Isolate 中运行 [computation]，并返回其结果。

```dart
int slowFib(int n) =>
    n <= 1 ? 1 : slowFib(n - 1) + slowFib(n - 2);

// 在不阻塞当前 Isolate 的情况下进行计算。
var fib40 = await Isolate.run(() => slowFib(40));
```

如果 [computation] 是异步的（返回一个 `Future<R>`），则会在新的 Isolate 中等待该 Future，完成整个异步计算后再返回结果。

```dart
int slowFib(int n) =>
    n <= 1 ? 1 : slowFib(n - 1) + slowFib(n - 2);
Stream<int> fibStream() async* {
  for (var i = 0;; i++) yield slowFib(i);
}

// 返回 `Future<int>`。
var fib40 = await Isolate.run(() => fibStream().elementAt(40));
```

如果 [computation] 抛出异常，该 Isolate 会被终止，并且此函数会抛出相同的错误。

```dart import:convert
Future<int> eventualError() async {
  await Future.delayed(const Duration(seconds: 1));
  throw StateError("In a bad state!");
}

try {
  await Isolate.run(eventualError);
} on StateError catch (e, s) {
  print(e.message); // In a bad state!
  print(LineSplitter.split("$s").first); // Contains "eventualError"
}
```

任何未捕获的异步错误同样会终止该计算，但由于 [addErrorListener] 不提供原始错误对象，这些错误会以 [RemoteError] 的形式报告。

结果通过 [exit] 发送，这意味着它会在不复制的情况下发送到当前 Isolate。

[computation] 函数及其结果（或错误）必须是可以在 Isolate 之间发送的。无法发送的对象包括已打开的文件和套接字（详情参阅 [SendPort.send]）。

如果 [computation] 是一个闭包，由于 Dart 实现的局限性，它可能会隐式地将意料之外的状态发送到目标 Isolate。这可能导致性能问题、内存占用增加（参见 http://dartbug.com/36983），或者，如果该状态中包含无法在 Isolate 之间传递的对象，则会导致运行时失败。

```dart import:convert import:io

void serializeAndWrite(File f, Object o) async {
  final openFile = await f.open(mode: FileMode.append);
  Future writeNew() async {
    // 会失败，报错信息为：
    // "Invalid argument(s): Illegal argument in isolate message"
    // 因为 `openFile` 被闭包捕获了。
    final encoded = await Isolate.run(() => jsonEncode(o));
    await openFile.writeString(encoded);
    await openFile.flush();
    await openFile.close();
  }

  if (await openFile.position() == 0) {
    await writeNew();
  }
}
```

在这种情况下，你可以创建一个新函数来调用 [Isolate.run]，并将所有需要的状态都作为参数传入。

```dart import:convert import:io

void serializeAndWrite(File f, Object o) async {
  final openFile = await f.open(mode: FileMode.append);
  Future writeNew() async {
    Future<String> encode(o) => Isolate.run(() => jsonEncode(o));
    final encoded = await encode(o);
    await openFile.writeString(encoded);
    await openFile.flush();
    await openFile.close();
  }

  if (await openFile.position() == 0) {
    await writeNew();
  }
}
```

[debugName] 仅用于在调试时为新 Isolate 命名。

### spawn

```dart
Future<Isolate> spawn(
  void entryPoint(T message),
  T message, {
  bool paused = false,
  bool errorsAreFatal = true,
  SendPort? onExit,
  SendPort? onError,
  String? debugName,
})
```

生成一个与当前 Isolate 共享相同代码的新 Isolate。

参数 [entryPoint] 指定了在生成的 Isolate 中要调用的初始函数。该入口函数会在新 Isolate 中被调用，并以 [message] 作为唯一参数。

[entryPoint] 函数必须能够以单个参数被调用，也就是说，它必须至少接受一个位置参数，且必需的位置参数最多只能有一个。该函数可以接受任意数量的可选参数，只要它 _能够_ 仅用一个参数调用即可。如果 [entryPoint] 是一个闭包，由于 Dart 实现的局限性，它可能会隐式地将意料之外的状态发送到目标 Isolate。这可能导致性能问题、内存占用增加（参见 http://dartbug.com/36983），或者，如果该状态中包含无法在 Isolate 之间传递的对象，则会导致运行时失败。示例参阅 [run]。

[message] 必须是可以在 Isolate 之间发送的。无法发送的对象包括已打开的文件和套接字（详情参阅 [SendPort.send]）。通常，初始的 [message] 会包含一个 [SendPort]，以便生成者和被生成者之间能够相互通信。

如果 [paused] 参数设置为 `true`，该 Isolate 将在以 [message] 调用 [entryPoint] 函数之前，以暂停状态启动，效果如同一开始就调用了 `isolate.pause(isolate.pauseCapability)`。要恢复该 Isolate，可调用 `isolate.resume(isolate.pauseCapability)`。

如果提供了 [errorsAreFatal]、[onExit] 和/或 [onError] 参数，该 Isolate 的行为就如同在其开始运行之前，分别调用了 [setErrorsFatal]、[addOnExitListener] 和 [addErrorListener]，并传入对应参数且已完成处理。

如果提供了 [debugName]，生成的 [Isolate] 就可以在调试器和日志中通过这个名称加以识别。

如果省略 [errorsAreFatal]，平台可能会选择默认行为，或继承当前 Isolate 的行为。

你也可以在返回的 Isolate 上调用 [setErrorsFatal]、[addOnExitListener] 和 [addErrorListener] 方法，但除非该 Isolate 是以 [paused] 状态启动的，否则它可能在这些方法执行完成之前就已经终止了。

返回一个 Future；如果生成成功，该 Future 会以一个 [Isolate] 实例完成，否则会以错误完成。

可以预期，一个 Isolate 的基础内存开销大约在 30 KB 量级。

### spawnUri

```dart
Future<Isolate> spawnUri(
  Uri uri,
  List<String> args,
  message, {
  bool paused = false,
  SendPort? onExit,
  SendPort? onError,
  bool errorsAreFatal = true,
  bool? checked,
  Map<String, String>? environment,
  @Deprecated('The packages/ dir is not supported in Dart 2')
  Uri? packageRoot,
  Uri? packageConfig,
  bool automaticPackageResolution = false,
  String? debugName,
})
```

生成一个运行 [uri] 所指定脚本文件的 Isolate。

创建并生成一个新 Isolate，运行以 [uri] 文件为入口点（提供 `main` 方法）的 Dart 程序。这个新 Isolate 属于一个新的 [Isolate 组][]，不同于生成它的那个 Isolate 所在的 Isolate 组。

[Isolate 组]: https://dart.dev/language/concurrency#performance-and-isolate-groups

该 Isolate 会开始执行给定 URI 所指向库的顶层 `main` 函数。

目标 `main` 必须能够以零个、一个或两个参数调用。示例：

- `main()`
- `main(args)`
- `main(args, message)`

如果存在 `args` 参数，则会被设置为提供的 [args] 列表；如果存在 `message` 参数，则会被设置为初始的 [message]。如果 [message] 参数的运行时类型无法赋值给 `main` 方法的第二个参数，则会发生运行时错误。

如果 [paused] 参数设置为 `true`，该 Isolate 将以暂停状态启动，效果如同一开始就调用了 `isolate.pause(isolate.pauseCapability)`。要恢复该 Isolate，可调用 `isolate.resume(isolate.pauseCapability)`。

如果提供了 [errorsAreFatal]、[onExit] 和/或 [onError] 参数，该 Isolate 的行为就如同在其开始运行之前，分别调用了 [setErrorsFatal]、[addOnExitListener] 和 [addErrorListener]，并传入对应参数且已完成处理。

你也可以在返回的 Isolate 上调用 [setErrorsFatal]、[addOnExitListener] 和 [addErrorListener] 方法，但除非该 Isolate 是以 [paused] 状态启动的，否则它可能在这些方法执行完成之前就已经终止了。

[checked] 参数控制是否在创建的 Isolate 中启用断言。在生产模式（production-mode）程序中，此参数会被忽略，所有 Isolate 中的断言始终处于禁用状态。否则，如果提供了 `true` 或 `false` 值，创建的 Isolate 中的断言就会相应地被启用或禁用。如果提供 `null` 或未提供该参数，那么当且仅当生成 Isolate 中启用了断言时，创建的 Isolate 中才会启用断言。

并非总能遵循 `checked` 参数的设置。如果 Isolate 的代码是预编译的，可能就无法动态更改 checked 模式的设置。在这种情况下，`checked` 参数会被忽略。

如果提供了 [packageConfig] 参数，则会使用它来查找生成的 Isolate 的包解析配置文件位置。

如果提供了 [automaticPackageResolution] 参数，那么生成的 Isolate 中包源码的位置会被自动确定。

[environment] 是一个从字符串到字符串的映射，生成的 Isolate 在查找 [String.fromEnvironment] 的值时会用到它。系统本身也可能会向 environment 中添加自己的条目。如果省略 `environment`，生成的 Isolate 将拥有与生成它的 Isolate 相同的环境声明。

警告：并非所有平台都已实现 [environment] 参数。

如果提供了 [debugName]，生成的 [Isolate] 就可以在调试器和日志中通过这个名称加以识别。

返回一个 Future；如果生成成功，该 Future 会以一个 [Isolate] 实例完成，否则会以错误完成。

## 实例属性

### controlPort

用于向该 Isolate 发送控制消息的控制端口。

控制端口用于标识该 Isolate。

借助 `Isolate` 对象，可以通过控制端口发送控制消息。

某些控制消息要求随消息一起传递特定的能力（参阅 [pauseCapability] 和 [terminateCapability]），否则该消息会被该 Isolate 忽略。

### debugName

无设置器
出于调试目的显示的 [Isolate] 名称。

可以通过 [spawn] 和 [spawnUri] 中的 `debugName` 参数来设置该名称。

该名称并不能唯一标识某个 Isolate。同一进程中的多个 Isolate 可能拥有相同的 `debugName`。

对于给定的 Isolate，此值与 C 嵌入 API 中 `Dart_DebugName` 返回的值，以及 [IsolateMirror] 中的 `debugName` 属性值相同。

### errors

无设置器
返回一个广播流，包含该 Isolate 中未捕获的错误。

每个错误都会作为流上的一个错误事件提供。

实际的错误对象和堆栈跟踪（stackTrace）不一定与实际 Isolate 中的对象类型相同，但它们的 [Object.toString] 结果始终一致。

此流基于 [addErrorListener] 和 [removeErrorListener] 实现。

### isPinnedToCurrentThread

无设置器
该 Isolate 是否已固定到当前操作系统线程上。

等价于 Dart VM C API 中的 `Dart_GetCurrentThreadOwnsIsolate`。

### onEvent

该 Isolate 的事件通知回调。

对于该 Isolate 需要响应的每一个新事件，提供的回调都会被调用一次。之后可以通过调用 [Isolate.handleEvent] 来排空待处理的事件。

提供的 [callback] 必须是深度不可变的，并且会在任意线程上被调用，不一定处于任何 Isolate 内部。参阅 [NativeCallable.isolateGroupBound]。

重要提示：_不得_ 在 `callback` 中调用 [Isolate.handleEvent]，否则会导致 Dart 执行环境发生死锁。

类似于 Dart VM C API 中的 `Dart_SetMessageNotifyCallback`。

### pauseCapability

授予暂停该 Isolate 能力的 Capability。

[pause] 需要用到此能力。如果该能力为 `null`，或者不是 [controlPort] 所标识的 Isolate 正确的暂停能力，那么调用 [pause] 将不会产生任何效果。

如果该 Isolate 是以暂停状态生成的，可以将此能力作为参数传给 [resume] 方法，以恢复这个已暂停的 Isolate。

### terminateCapability

授予终止该 Isolate 能力的 Capability。

[kill] 和 [setErrorsFatal] 需要用到此能力。如果该能力为 `null`，或者不是 [controlPort] 所标识的 Isolate 正确的终止能力，那么调用这些方法将不会产生任何效果。

## 实例方法

### addErrorListener

```dart
void addErrorListener(SendPort port)
```

请求将该 Isolate 中未捕获的错误发送回 [port]。

错误会以包含两个元素的列表形式发送回来。第一个元素是错误的 `String` 表示形式，通常是通过对该错误调用 `toString` 生成的。第二个元素是随附堆栈跟踪的 `String` 表示形式，如果没有提供堆栈跟踪，则为 `null`。要将其转换回 [StackTrace] 对象，可使用 [StackTrace.fromString]。

多次使用同一个端口进行监听不会有任何额外效果。一个端口对每个错误只会收到一次，也只需要用 [removeErrorListener] 移除一次即可。

关闭与该端口关联的接收端口，并不会阻止该 Isolate 发送未捕获的错误，这些错误只会因此丢失。应改用 [removeErrorListener] 来停止在 [port] 上接收错误。

由于各 Isolate 是并发运行的，该 Isolate 有可能在错误监听器建立之前就已退出。要避免这种情况，可以让该 Isolate 以暂停状态启动，添加监听器后再恢复该 Isolate。

### addOnExitListener

```dart
void addOnExitListener(SendPort responsePort, {Object? response})
```

请求在该 Isolate 终止时，在 [responsePort] 上发送一条退出消息。

该 Isolate 会在终止前的最后一步，把 [response] 作为消息发送到 [responsePort] 上。消息发送完毕后，该 Isolate 将不再运行任何代码。

多次添加同一个端口，只会让它收到一条退出消息，且使用的是最后一次添加的响应值；同样只需要调用一次 [removeOnExitListener] 即可移除。

如果该 Isolate 在收到此请求之前已经终止，则不会发送退出消息。

[response] 对象必须遵循与 [SendPort.send] 从另一个 Isolate 组向某个 Isolate 发送消息时相同的限制；只允许使用可以发送给所有 Isolate 的简单值，例如 `null`、布尔值、数字或字符串。

由于各 Isolate 是并发运行的，该 Isolate 有可能在退出监听器建立之前就已退出，此时不会在 [responsePort] 上发送任何响应。要避免这种情况，可以使用生成函数中对应的参数，或者让该 Isolate 以暂停状态启动，添加监听器后再恢复该 Isolate。

### handleEvent

```dart
void handleEvent()
```

为该 Isolate 处理至多一个待处理事件。

如果没有待处理的事件，此函数不会执行任何操作。

此函数会阻塞，直到它获得对目标 Isolate 的独占访问权限为止。只有在目标 Isolate 事件循环两轮之间、且没有其他线程正在该目标 Isolate 中执行代码时，才能进入该 Isolate 进行同步执行。

类似于 Dart VM C API 中的 `Dart_HandleMessage`。

### kill

```dart
void kill({int priority = beforeNextEvent})
```

请求该 Isolate 关闭。

该请求要求 Isolate 自行终止。[priority] 参数指定了这一操作必须发生的时机。

如果提供了 [priority]，它必须是 [immediate] 或 [beforeNextEvent]（默认值）之一。关闭操作会根据优先级在不同时机执行：

- `immediate`：该 Isolate 会尽快关闭。控制消息按顺序处理，因此此前从该 Isolate 发出的所有控制事件都会先被处理完毕。关闭时机不会晚于使用 `beforeNextEvent` 时的时机；如果系统有办法在更早的时间点（甚至在另一个事件执行期间）就能干净地关闭，那么关闭可能会更早发生。
- `beforeNextEvent`：关闭操作会被安排在下一次控制权返回到接收方 Isolate 事件循环时进行，即在当前事件以及任何已计划的控制事件都完成之后。

如果 [terminateCapability] 为 `null`，或者不是 [controlPort] 所标识 Isolate 的终止能力，接收方 Isolate 将忽略该 kill 请求。

### pause

```dart
Capability pause([Capability? resumeCapability])
```

请求该 Isolate 暂停。

该 Isolate 收到暂停命令后，会停止处理事件循环队列中的事件，但仍可能因为计时器或接收端口消息等原因，继续向队列中添加新事件。该 Isolate 恢复后，会开始处理已排入队列的事件。

暂停请求通过该 Isolate 的命令端口发送，这会绕过接收方 Isolate 的事件循环。暂停会在收到请求时立即生效，按照当时的状态暂停事件循环。

[resumeCapability] 用于标识此次暂停，之后必须使用它调用 [resume] 才能结束这次暂停。如果省略 [resumeCapability]，则会创建并使用一个新的能力对象。

如果使用同一个能力多次暂停某个 Isolate，只需用该能力恢复一次，就能结束这次暂停。

如果某个 Isolate 是用多个不同的能力暂停的，则必须分别结束每一次暂停，该 Isolate 才能恢复运行。

返回用于结束此次暂停所需的能力。它要么就是 [resumeCapability]，要么在省略 [resumeCapability] 时是一个新创建的能力。

如果 [pauseCapability] 为 `null`，或者不是 [controlPort] 所标识 Isolate 的暂停能力，接收方 Isolate 将忽略该暂停请求。

### ping

```dart
void ping(
  SendPort responsePort, {
  Object? response,
  int priority = immediate,
})
```

请求该 Isolate 在 [responsePort] 上发送 [response]。

[response] 对象必须遵循与 [SendPort.send] 从另一个 Isolate 组向某个 Isolate 发送消息时相同的限制；只允许使用可以发送给所有 Isolate 的简单值，例如 `null`、布尔值、数字或字符串。

如果该 Isolate 处于存活状态，它最终会在响应端口上发送 `response`（默认值为 `null`）。

[priority] 必须是 [immediate] 或 [beforeNextEvent] 之一。响应的发送时机取决于 ping 的类型：

- `immediate`：该 Isolate 一收到控制消息就立即响应。这发生在来自同一 Isolate 的任何先前控制消息都已被接收和处理之后，但可能是在另一个事件的执行过程中。
- `beforeNextEvent`：响应会被安排在下一次控制权返回到接收方 Isolate 事件循环时发送，即在当前事件以及任何已计划的控制事件都完成之后。

### removeErrorListener

```dart
void removeErrorListener(SendPort port)
```

停止监听该 Isolate 中未捕获的错误。

请求该 Isolate 不再向 [port] 发送未捕获的错误。如果该 Isolate 本来就不会向 [port] 发送未捕获错误 —— 无论是因为该端口从未通过 [addErrorListener] 添加过，还是已经被移除 —— 此请求都会被忽略。

如果同一个端口曾多次通过 [addErrorListener] 传入，只需调用一次 `removeErrorListener` 即可使其停止接收未捕获的错误。

在此请求被接收并处理之前，该 Isolate 仍可能继续发送未捕获错误的消息。

### removeOnExitListener

```dart
void removeOnExitListener(SendPort responsePort)
```

停止监听该 Isolate 的退出消息。

请求该 Isolate 不再向 [responsePort] 发送退出消息。如果该 Isolate 本来就不会向 [responsePort] 发送退出消息 —— 无论是因为该端口从未通过 [addOnExitListener] 添加过，还是已经被移除 —— 此请求都会被忽略。

如果同一个端口曾多次通过 [addOnExitListener] 传入，只需调用一次 `removeOnExitListener` 即可使其停止接收退出消息。

关闭与 [responsePort] 关联的接收端口，并不会阻止该 Isolate 发送未捕获的错误，这些错误只会因此丢失。

如果该 Isolate 在此请求被接收并处理之前就已终止，仍可能会发送退出消息。

### resume

```dart
void resume(Capability resumeCapability)
```

恢复一个已暂停的 Isolate。

向某个 Isolate 发送一条消息，请求它结束此前请求的一次暂停。

当所有有效的暂停请求都被取消后，该 Isolate 将继续处理事件并处理正常的消息。

如果 [resumeCapability] 不是此前用于暂停该 Isolate 的能力，或者已经被用来结束过那次暂停，此次恢复调用将不会产生任何效果。

### runEventLoopSync

```dart
void runEventLoopSync()
```

在当前线程上同步运行目标 Isolate 的事件循环。

此函数会阻塞，直到它获得对目标 Isolate 的独占访问权限为止。只有在目标 Isolate 事件循环两轮之间、且没有其他线程正在该目标 Isolate 中执行代码时，才能进入该 Isolate 进行同步执行。

一旦该 Isolate 不再有任何保持存活（keep-alive）的开放接收端口，此函数就会返回。

该 Isolate 会被标记为固定到当前线程。

类似于 Dart VM C API 中的 `Dart_RunLoop`，但与 `Dart_RunLoop` 不同的是，此函数会在当前线程上执行该 Isolate 的事件循环，而不是将其委托给线程池。

如果目标 Isolate 已固定到另一个线程，或者已经有一个事件循环在运行，则会抛出错误。

### runSync

```dart
R runSync(R Function() f)
```

在给定 Isolate 的上下文中执行给定的函数。

如果目标 Isolate 正在运行，此函数会抛出异常。

如果目标 Isolate 已固定到另一个线程、因而无法从当前线程进入，则会抛出错误。参阅 [pinToCurrentThread] 和 [isPinnedToCurrentThread]。

如果目标 Isolate 属于另一个 Isolate 组，则会抛出错误。

如果 [f] 不是深度不可变的，则会抛出错误。

如果 [f] 返回的结果不是深度不可变的，则会抛出错误。

### setErrorsFatal

```dart
void setErrorsFatal(bool errorsAreFatal)
```

设置未捕获的错误是否会终止该 Isolate。

如果错误被设置为致命的，任何未捕获的错误都会终止该 Isolate 的事件循环并关闭该 Isolate。

此调用需要该 Isolate 的 [terminateCapability]。如果该能力缺失或不正确，则不会做出任何更改。

由于各 Isolate 是并发运行的，接收方 Isolate 有可能在通过此方法发出的请求被接收和处理之前，就因为某个错误而退出。要避免这种情况，可以使用生成函数中对应的参数，或者让该 Isolate 以暂停状态启动，将错误设置为非致命后再恢复该 Isolate。

### shutdownSync

```dart
void shutdownSync()
```

关闭目标 Isolate。

关闭该 Isolate 会停止其事件循环（不处理任何待处理消息），并关闭该 Isolate 所拥有的全部已开放接收端口。

此函数会阻塞，直到它获得对目标 Isolate 的独占访问权限为止。只有在目标 Isolate 事件循环两轮之间、且没有其他线程正在该目标 Isolate 中执行代码时，才能进入该 Isolate 进行同步执行。
