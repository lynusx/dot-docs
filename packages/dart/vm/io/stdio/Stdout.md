---
title: Stdout
slug: Stdout-class
---

An [IOSink] connected to either the standard out or error of the process.

Provides a _blocking_ `IOSink`, so using it to write will block until the output is written.

In some situations this blocking behavior is undesirable as it does not provide the same non-blocking behavior that `dart:io` in general exposes. Use the property [nonBlocking] to get an [IOSink] which has the non-blocking behavior.

This class can also be used to check whether `stdout` or `stderr` is connected to a terminal and query some terminal properties.

The [addError] API is inherited from [StreamSink] and calling it will result in an unhandled asynchronous error unless there is an error handler on [done].

The [lineTerminator] field is used by the [write], [writeln], [writeAll] and [writeCharCode] methods to translate `"\n"`. By default, `"\n"` is output literally.

## 实例属性

### hasTerminal

no setter
Whether there is a terminal attached to stdout.

### nonBlocking

no setter
A non-blocking `IOSink` for the same output.

The returned `IOSink` will be initialized with an [encoding] of UTF-8 and will not do line ending conversion.

### supportsAnsiEscapes

no setter
Whether connected to a terminal that supports ANSI escape sequences.

Not all terminals are recognized, and not all recognized terminals can report whether they support ANSI escape sequences, so this value is a best-effort attempt at detecting the support.

The actual escape sequence support may differ between terminals, with some terminals supporting more escape sequences than others, and some terminals even differing in behavior for the same escape sequence.

The ANSI color selection is generally supported.

Currently, a `TERM` environment variable containing the string `xterm` will be taken as evidence that ANSI escape sequences are supported. On Windows, only versions of Windows 10 after v.1511 ("TH2", OS build 10586) will be detected as supporting the output of ANSI escape sequences, and only versions after v.1607 ("Anniversary Update", OS build 14393) will be detected as supporting the input of ANSI escape sequences.

### terminalColumns

no setter
The number of columns of the terminal.

If no terminal is attached to stdout, a [StdoutException] is thrown. See [hasTerminal] for more info.

### terminalLines

no setter
The number of lines of the terminal.

If no terminal is attached to stdout, a [StdoutException] is thrown. See [hasTerminal] for more info.
