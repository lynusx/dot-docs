---
title: Stdin
slug: Stdin-class
---

The standard input stream of the process.

Allows both synchronous and asynchronous reads from the standard input stream.

Mixing synchronous and asynchronous reads is undefined.

## 实例属性

### echoMode

no setter
Whether echo mode is enabled on [stdin].

If disabled, input from the console will not be echoed.

Default depends on the parent process, but is usually enabled.

On POSIX systems this mode is the `echo` local terminal mode. Before Dart 2.18, it also controlled the `echonl` mode, which is now controlled by [echoNewlineMode].

On Windows this mode can only be enabled if [lineMode] is enabled as well.

### echoNewlineMode

no setter
Whether echo newline mode is enabled on [stdin].

If enabled, newlines from the terminal will be echoed even if the regular [echoMode] is disabled. This mode may require `lineMode` to be turned on to have an effect.

Default depends on the parent process, but is usually disabled.

On POSIX systems this mode is the `echonl` local terminal mode.

On Windows this mode cannot be set.

### hasTerminal

no setter
Whether there is a terminal attached to stdin.

### lineMode

no setter
Whether line mode is enabled on [stdin].

If enabled, characters are delayed until a newline character is entered. If disabled, characters will be available as typed.

Default depends on the parent process, but is usually enabled.

On POSIX systems this mode is the `icanon` local terminal mode.

On Windows this mode can only be disabled if [echoMode] is disabled as well.

### supportsAnsiEscapes

no setter
Whether connected to a terminal that supports ANSI escape sequences.

Not all terminals are recognized, and not all recognized terminals can report whether they support ANSI escape sequences, so this value is a best-effort attempt at detecting the support.

The actual escape sequence support may differ between terminals, with some terminals supporting more escape sequences than others, and some terminals even differing in behavior for the same escape sequence.

The ANSI color selection is generally supported.

Currently, a `TERM` environment variable containing the string `xterm`, `screen`, `rxvt`, or `tmux` will be taken as evidence that ANSI escape sequences are supported. On Windows, only versions of Windows 10 after v.1511 ("TH2", OS build 10586) will be detected as supporting the output of ANSI escape sequences, and only versions after v.1607 ("Anniversary Update", OS build 14393) will be detected as supporting the input of ANSI escape sequences.

## 实例方法

### readByteSync

```dart
int readByteSync()
```

Synchronously reads a byte from stdin.

This call will block until a byte is available.

If at end of file, -1 is returned.

### readLineSync

```dart
String? readLineSync({
  Encoding encoding = systemEncoding,
  bool retainNewlines = false,
})
```

Reads a line from stdin.

Blocks until a full line is available.

Lines may be terminated by either `<CR><LF>` or `<LF>`. On Windows, in cases where the [stdioType] of stdin is [StdioType.terminal], the terminator may also be a single `<CR>`.

Input bytes are converted to a string by [encoding]. If [encoding] is omitted, it defaults to [systemEncoding].

If [retainNewlines] is `false`, the returned string will not include the final line terminator. If `true`, the returned string will include the line terminator. Default is `false`.

If end-of-file is reached after any bytes have been read from stdin, that data is returned without a line terminator. Returns `null` if no bytes preceded the end of input.
