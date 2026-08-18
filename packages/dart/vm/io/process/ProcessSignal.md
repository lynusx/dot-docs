---
title: ProcessSignal
slug: ProcessSignal-class
---

On Posix systems, [ProcessSignal] is used to send a specific signal to a child process, see `Process.kill`.

Some [ProcessSignal]s can also be watched, as a way to intercept the default signal handler and implement another. See [ProcessSignal.watch] for more information.

## 实例属性

### name

The POSIX-standardized name of the signal e.g. [ProcessSignal.name] will be "SIGHUP" for [ProcessSignal.sighup].

### signalNumber

The numeric constant for the signal e.g. [ProcessSignal.signalNumber] will be 1 for [ProcessSignal.sighup] on most platforms.

## 实例方法

### watch

```dart
Stream<ProcessSignal> watch()
```

Watch for process signals.

The following [ProcessSignal]s can be listened to:

- [ProcessSignal.sighup].
- [ProcessSignal.sigint]. Signal sent by e.g. CTRL-C.
- [ProcessSignal.sigterm]. Not available on Windows.
- [ProcessSignal.sigusr1]. Not available on Windows.
- [ProcessSignal.sigusr2]. Not available on Windows.
- [ProcessSignal.sigwinch]. Not available on Windows.

Other signals are disallowed, as they may be used by the VM.

A signal can be watched multiple times, from multiple isolates, where all callbacks are invoked when signaled, in no specific order.
