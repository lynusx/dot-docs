---
title: ProcessSignal
slug: ProcessSignal-class
---

在 Posix 系统上，[ProcessSignal] 用于向子进程发送指定信号，参见 `Process.kill`。

部分 [ProcessSignal] 也可以被监听，以此拦截默认的信号处理程序并实现自定义处理逻辑。更多信息请参阅 [ProcessSignal.watch]。

## 实例属性

### name

该信号符合 POSIX 标准的名称，例如 [ProcessSignal.sighup] 对应的 [ProcessSignal.name] 为 "SIGHUP"。

### signalNumber

该信号的数字常量，例如在大多数平台上 [ProcessSignal.sighup] 对应的 [ProcessSignal.signalNumber] 为 1。

## 实例方法

### watch

```dart
Stream<ProcessSignal> watch()
```

监听进程信号。

可以监听以下 [ProcessSignal]：

- [ProcessSignal.sighup]。
- [ProcessSignal.sigint]。例如按下 CTRL-C 时发送的信号。
- [ProcessSignal.sigterm]。在 Windows 上不可用。
- [ProcessSignal.sigusr1]。在 Windows 上不可用。
- [ProcessSignal.sigusr2]。在 Windows 上不可用。
- [ProcessSignal.sigwinch]。在 Windows 上不可用。

不允许监听其他信号，因为它们可能被 VM 使用。

同一个信号可以被多个 isolate 多次监听，信号触发时会调用所有回调，调用顺序不固定。
