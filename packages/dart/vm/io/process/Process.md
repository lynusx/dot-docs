---
title: Process
slug: Process-class
---

用于执行程序的手段。

使用静态方法 [start] 和 [run] 可以启动一个新进程。run 方法以非交互方式运行进程直至完成；相比之下，start 方法允许代码与正在运行的进程进行交互。

## 使用 run 方法启动进程

下面的代码示例使用 run 方法创建一个进程，运行 UNIX 命令 `ls`，用于列出目录内容。进程终止时，run 方法会以一个 [ProcessResult] 对象完成，该对象提供了对进程输出和退出码的访问。run 方法不会返回 `Process` 对象，这样可以防止代码与正在运行的进程进行交互。

```dart
import 'dart:io';

main() async {
  // 在类 UNIX 系统上列出当前目录下的所有文件。
  var result = await Process.run('ls', ['-l']);
  print(result.stdout);
}
```

## 使用 start 方法启动进程

以下示例使用 start 创建进程。start 方法返回一个 `Process` 对象的 [Future]。当该 future 完成时，进程已启动，代码可以与该进程进行交互：写入 stdin、监听 stdout 等等。

以下示例启动 UNIX 的 `cat` 工具，该工具在不带命令行参数时会回显其输入。程序向进程的标准输入流写入数据，并打印其标准输出流中的数据。

```dart
import 'dart:io';
import 'dart:convert';

main() async {
  var process = await Process.start('cat', []);
  process.stdout
      .transform(utf8.decoder)
      .forEach(print);
  process.stdin.writeln('Hello, world!');
  process.stdin.writeln('Hello, galaxy!');
  process.stdin.writeln('Hello, universe!');
}
```

## 标准 I/O 流

正如前面代码示例所展示的，可以通过 [stdout] 获取器与 `Process` 的标准输出流交互，也可以通过 [stdin] 获取器与 `Process` 的标准输入流交互。此外，`Process` 还提供了 [stderr] 获取器，用于访问 `Process` 的标准错误流。

`Process` 的流与当前程序的顶层流是相互独立的。

**注意：** `stdin`、`stdout` 和 `stderr` 是通过父进程与所生成子进程之间的管道实现的。这些管道的容量是有限的。如果子进程向 stderr 或 stdout 写入的数据超出该限制，而这些输出又没有被读取，子进程就会阻塞，等待管道缓冲区腾出空间接受更多数据。例如：

```dart
import 'dart:io';

main() async {
  var process = await Process.start('cat', ['largefile.txt']);
  // 下面的 await 语句永远不会完成，因为子进程一直在
  // 等待其 stdout 被读取而被阻塞，永远不会退出。
  await process.stderr.forEach(print);
}
```

## 退出码

调用 [exitCode] 可以获取进程的退出码。退出码表示程序是成功终止的（通常以退出码 0 表示），还是出现了错误。

如果使用的是 start 方法，[exitCode] 可以通过 `Process` 对象上的一个 future 获取（如下方示例所示）；如果使用的是 run 方法，[exitCode] 可以通过 [ProcessResult] 实例上的一个获取器获取。

```dart
import 'dart:io';

main() async {
  var process = await Process.start('ls', ['-l']);
  var exitCode = await process.exitCode;
  print('exit code: $exitCode');
}
```

## 静态方法

### killPid

```dart
bool killPid(
  int pid, [
  ProcessSignal signal = ProcessSignal.sigterm,
])
```

杀掉 id 为 [pid] 的进程。

在可能的情况下，会向 id 为 [pid] 的进程发送 [signal]，Linux 和 OS X 均支持此方式。默认信号为 [ProcessSignal.sigterm]，通常会终止该进程。

在不支持信号的平台上（包括 Windows），此调用只会以特定于平台的方式终止 id 为 [pid] 的进程，[signal] 参数会被忽略。

如果信号成功送达该进程，则返回 `true`；否则表示信号无法发送，通常意味着该进程已经不存在了。

### run

```dart
Future<ProcessResult> run(
  String executable,
  List<String> arguments, {
  String? workingDirectory,
  Map<String, String>? environment,
  bool includeParentEnvironment = true,
  bool runInShell = false,
  Encoding? stdoutEncoding = systemEncoding,
  Encoding? stderrEncoding = systemEncoding,
})
```

启动一个进程，并以非交互方式运行它直至完成。所运行的进程是 [executable]，并使用指定的 [arguments]。

建议为 [executable] 使用绝对路径，因为解析 [executable] 路径的方式因平台而异。在 Windows 上，解析 [executable] 路径时会忽略 [environment] 映射参数中设置的任何 `PATH`，以及 [workingDirectory] 参数中设置的路径。

使用 [workingDirectory] 设置进程的工作目录。请注意，在某些平台上，目录切换发生在执行进程之前，这在为可执行文件和参数使用相对路径时可能会产生影响。

使用 [environment] 设置进程的环境变量。如果未设置，则继承父进程的环境。目前只支持 US-ASCII 范围内的环境变量，如果传入包含 US-ASCII 范围之外码点的环境变量，很可能会出错。

如果 [includeParentEnvironment] 为 `true`，进程的环境将包含父进程的环境，且以 [environment] 为优先。默认值为 `true`。

如果 [runInShell] 为 true，进程将通过系统 shell 生成。在 Linux 和 OS X 上使用 `/bin/sh`，在 Windows 上使用 `%WINDIR%\system32\cmd.exe`。

**注意**：在 Windows 上，如果 [executable] 是一个批处理文件（"_.bat" 或 "_.cmd"），无论 [runInShell] 的值是什么，操作系统都可能会在系统 shell 中启动它。这可能导致参数按照 shell 规则被解析。例如：

```
void main() async {
  // 会启动记事本。
  await Process.run('test.bat', ['test&notepad.exe']);
}
```

用于将 `stdout` 和 `stderr` 解码为文本的编码由 [stdoutEncoding] 和 [stderrEncoding] 控制。默认编码为 [systemEncoding]。如果使用 `null`，则不进行解码，[ProcessResult] 将保存二进制数据。

返回一个 `Future<ProcessResult>`，在进程运行结束后以运行结果（即退出码、标准输出和标准错误）完成。

以下代码在 Linux 上使用 `Process.run` 在文件 `test.dart` 中查找 `main`。

```dart
var result = await Process.run('grep', ['-i', 'main', 'test.dart']);
stdout.write(result.stdout);
stderr.write(result.stderr);
```

### runSync

```dart
ProcessResult runSync(
  String executable,
  List<String> arguments, {
  String? workingDirectory,
  Map<String, String>? environment,
  bool includeParentEnvironment = true,
  bool runInShell = false,
  Encoding? stdoutEncoding = systemEncoding,
  Encoding? stderrEncoding = systemEncoding,
})
```

启动一个进程并运行它直至完成。这是一个同步调用，会阻塞直到子进程终止。

参数与 [Process.run] 相同。

返回一个 [ProcessResult]，包含运行该进程的结果，即退出码、标准输出和标准错误。

### start

```dart
Future<Process> start(
  String executable,
  List<String> arguments, {
  String? workingDirectory,
  Map<String, String>? environment,
  bool includeParentEnvironment = true,
  bool runInShell = false,
  ProcessStartMode mode = ProcessStartMode.normal,
})
```

启动一个进程，运行 [executable]，并使用指定的 [arguments]。

返回一个 `Future<Process>`，当进程成功启动后以一个 [Process] 实例完成。该 [Process] 对象可用于与该进程交互。如果进程无法启动，返回的 [Future] 会以异常完成。

建议为 [executable] 使用绝对路径，因为解析 [executable] 路径的方式因平台而异。在 Windows 上，解析 [executable] 路径时会忽略 [environment] 映射参数中设置的任何 `PATH`，以及 [workingDirectory] 参数中设置的路径。

使用 [workingDirectory] 设置进程的工作目录。请注意，在某些平台上，目录切换发生在执行进程之前，这在为可执行文件和参数使用相对路径时可能会产生影响。

使用 [environment] 设置进程的环境变量。如果未设置，则继承父进程的环境。目前只支持 US-ASCII 范围内的环境变量，如果传入包含 US-ASCII 范围之外码点的环境变量，很可能会出错。

如果 [includeParentEnvironment] 为 `true`，进程的环境将包含父进程的环境，且以 [environment] 为优先。默认值为 `true`。

如果 [runInShell] 为 `true`，进程将通过系统 shell 生成。在 Linux 和 OS X 上使用 `/bin/sh`，在 Windows 上使用 `%WINDIR%\system32\cmd.exe`。

**注意**：在 Windows 上，如果 [executable] 是一个批处理文件（"_.bat" 或 "_.cmd"），无论 [runInShell] 的值是什么，操作系统都可能会在系统 shell 中启动它。这可能导致参数按照 shell 规则被解析。例如：

```
void main() async {
  // 会启动记事本。
  Process.start('test.bat', ['test&notepad.exe']);
}
```

使用 `Process.start` 启动的进程，其 [stdout] 和 [stderr] 流上到达的所有数据都必须被读取。如果没有读取流上的全部数据，由于仍有待处理的数据，底层系统资源将不会被释放。

以下代码在 Linux 上使用 `Process.start` 在文件 `test.dart` 中查找 `main`。

```dart
var process = await Process.start('grep', ['-i', 'main', 'test.dart']);
stdout.addStream(process.stdout);
stderr.addStream(process.stderr);
```

如果 [mode] 为 [ProcessStartMode.normal]（默认值），启动的子进程的 `stdin`、`stdout` 和 `stderr` 会与其父进程相连。只要子进程仍在运行，父进程就不会退出，除非父进程调用了 [exit]。如果父进程调用了 [exit]，父进程会被终止，但子进程会继续运行。

如果 `mode` 为 [ProcessStartMode.detached]，会创建一个分离进程。分离进程与其父进程没有任何连接，即使父进程终止，它也能继续自行运行。从分离进程中唯一可获取的信息是其 `pid`；它的 `stdin`、`stdout` 或 `stderr` 均无连接，其退出码在进程终止时也不可获取。

如果 `mode` 为 [ProcessStartMode.detachedWithStdio]，会创建一个分离进程，其 `stdin`、`stdout` 和 `stderr` 是相连的，创建者可以通过这些流与子进程通信。即使这些通信通道被关闭或父进程终止，该分离进程也会继续运行。其退出码在进程终止时不可获取。

`mode` 的默认值为 `ProcessStartMode.normal`。

## 实例属性

### exitCode

no setter
一个 `Future`，在进程结束时以其退出码完成。

对于以 [ProcessStartMode.detached] 或 [ProcessStartMode.detachedWithStdio] 方式运行的进程，退出码不可用，此时使用该获取器会抛出 [StateError]。

退出码的处理方式因平台而异。

在 Linux 和 OS X 上，正常的退出码是 `[0..255]` 范围内的正值。如果进程是因收到信号而终止的，退出码将是 `[-255..-1]` 范围内的负值，其绝对值即为信号编号。例如，如果进程因段错误而崩溃，退出码将是 -11，因为 SIGSEGV 信号的编号是 11。

在 Windows 上，进程可以报告任意 32 位值作为退出码。返回退出码时，该值会被转换为有符号值。一些特殊值用于报告因某些系统事件导致的终止。例如，如果进程因访问违规而崩溃，32 位退出码为 `0xc0000005`，会作为负数 `-1073741819` 返回。要获取原始的 32 位值，可使用 `(0x100000000 + exitCode) & 0xffffffff`。

无法保证在返回的 future 完成时，[stdout] 和 [stderr] 已经报告完进程所有已缓冲的输出。要确保捕获到全部输出，请等待流上的 done 事件。

### pid

no setter
该进程的进程 id。

### stderr

no setter
以 `Stream` 形式表示的进程标准错误流。

**注意：** `stdin`、`stdout` 和 `stderr` 是通过父进程与所生成子进程之间的管道实现的。这些管道的容量是有限的。如果子进程向 stderr 或 stdout 写入的数据超出该限制，而这些输出又没有被读取，子进程就会阻塞，等待管道缓冲区腾出空间接受更多数据。例如：

```dart
import 'dart:io';

main() async {
  var process = await Process.start('cat', ['largefile.txt']);
  // 下面的 await 语句永远不会完成，因为子进程一直在
  // 等待其 stdout 被读取而被阻塞，永远不会退出。
  await process.stderr.forEach(print);
}
```

### stdin

no setter
以 [IOSink] 形式表示的进程标准输入流。

### stdout

no setter
以 `Stream` 形式表示的进程标准输出流。

**注意：** `stdin`、`stdout` 和 `stderr` 是通过父进程与所生成子进程之间的管道实现的。这些管道的容量是有限的。如果子进程向 stderr 或 stdout 写入的数据超出该限制，而这些输出又没有被读取，子进程就会阻塞，等待管道缓冲区腾出空间接受更多数据。例如：

```dart
import 'dart:io';

main() async {
  var process = await Process.start('cat', ['largefile.txt']);
  // 下面的 await 语句永远不会完成，因为子进程一直在
  // 等待其 stdout 被读取而被阻塞，永远不会退出。
  await process.stderr.forEach(print);
}
```

## 实例方法

### kill

```dart
bool kill([ProcessSignal signal = ProcessSignal.sigterm])
```

杀掉该进程。

在可能的情况下，会向该进程发送 [signal]，Linux 和 OS X 均支持此方式。默认信号为 [ProcessSignal.sigterm]，通常会终止该进程。

在不支持信号的平台上（包括 Windows），此调用只会以特定于平台的方式终止该进程，[signal] 参数会被忽略。

如果信号成功送达该进程，则返回 `true`；否则表示信号无法发送，通常意味着该进程已经不存在了。
