---
title: Stdin
slug: Stdin-class
---

进程的标准输入流。

允许对标准输入流进行同步和异步两种方式的读取。

混用同步和异步读取的行为是未定义的。

## 实例属性

### echoMode

no setter
[stdin] 上是否启用了回显模式。

如果禁用，控制台输入将不会被回显。

默认值取决于父进程，但通常是启用的。

在 POSIX 系统上，此模式对应终端的本地 `echo` 模式。在 Dart 2.18 之前，它还控制 `echonl` 模式，该模式现在由 [echoNewlineMode] 控制。

在 Windows 上，只有当 [lineMode] 也被启用时，此模式才能被启用。

### echoNewlineMode

no setter
[stdin] 上是否启用了换行回显模式。

如果启用，即使常规的 [echoMode] 被禁用，来自终端的换行符仍会被回显。此模式可能需要开启 `lineMode` 才能生效。

默认值取决于父进程，但通常是禁用的。

在 POSIX 系统上，此模式对应终端的本地 `echonl` 模式。

在 Windows 上无法设置此模式。

### hasTerminal

no setter
是否有终端连接到 stdin。

### lineMode

no setter
[stdin] 上是否启用了行模式。

如果启用，字符会延迟到输入换行符后才可用。如果禁用，字符在输入时即可读取。

默认值取决于父进程，但通常是启用的。

在 POSIX 系统上，此模式对应终端的本地 `icanon` 模式。

在 Windows 上，只有当 [echoMode] 也被禁用时，此模式才能被禁用。

### supportsAnsiEscapes

no setter
是否连接到支持 ANSI 转义序列的终端。

并非所有终端都能被识别，也并非所有能被识别的终端都能报告自己是否支持 ANSI 转义序列，因此该值只是对支持情况的一种尽力而为的检测。

实际的转义序列支持情况可能因终端而异，有些终端支持的转义序列比其他终端多，甚至有些终端对同一转义序列的行为也不同。

ANSI 颜色选择通常都受支持。

目前，如果 `TERM` 环境变量包含字符串 `xterm`、`screen`、`rxvt` 或 `tmux`，则会被视为支持 ANSI 转义序列的依据。在 Windows 上，只有 v.1511（"TH2"，操作系统内部版本 10586）之后的 Windows 10 版本才会被检测为支持 ANSI 转义序列的输出，只有 v.1607（"周年更新"，操作系统内部版本 14393）之后的版本才会被检测为支持 ANSI 转义序列的输入。

## 实例方法

### readByteSync

```dart
int readByteSync()
```

从 stdin 同步读取一个字节。

此调用会阻塞，直到有字节可用为止。

如果已到达文件末尾，则返回 -1。

### readLineSync

```dart
String? readLineSync({
  Encoding encoding = systemEncoding,
  bool retainNewlines = false,
})
```

从 stdin 读取一行。

阻塞，直到有完整的一行可用。

行可以由 `<CR><LF>` 或 `<LF>` 结束。在 Windows 上，如果 stdin 的 [stdioType] 为 [StdioType.terminal]，终止符也可能是单独的 `<CR>`。

输入的字节会通过 [encoding] 转换为字符串。如果省略 [encoding]，则默认为 [systemEncoding]。

如果 [retainNewlines] 为 `false`，返回的字符串将不包含末尾的行终止符；如果为 `true`，返回的字符串将包含行终止符。默认值为 `false`。

如果在从 stdin 读取了部分字节后到达文件末尾，则返回这些数据但不带行终止符。如果在到达输入末尾之前没有读取到任何字节，则返回 `null`。
