---
title: Stdout
slug: Stdout-class
---

连接到进程标准输出或标准错误的 [IOSink]。

提供的是一个**阻塞式**的 `IOSink`，因此用它写入数据时会阻塞，直到输出完成。

在某些场景下，这种阻塞行为并不理想，因为它不具备 `dart:io` 通常所提供的非阻塞行为。可使用 [nonBlocking] 属性获取具有非阻塞行为的 [IOSink]。

此类还可用于检查 `stdout` 或 `stderr` 是否连接到终端，并查询一些终端属性。

[addError] API 继承自 [StreamSink]，调用它将产生一个未处理的异步错误，除非在 [done] 上设置了错误处理器。

[lineTerminator] 字段被 [write]、[writeln]、[writeAll] 和 [writeCharCode] 方法用于转换 `"\n"`。默认情况下，`"\n"` 会按字面值原样输出。

## 实例属性

### hasTerminal

无设置器（setter）
是否有终端连接到 stdout。

### nonBlocking

无设置器（setter）
指向同一输出的非阻塞 `IOSink`。

返回的 `IOSink` 将以 UTF-8 [encoding] 初始化，且不会进行换行符转换。

### supportsAnsiEscapes

无设置器（setter）
是否连接到支持 ANSI 转义序列的终端。

并非所有终端都能被识别，也并非所有能被识别的终端都能报告自己是否支持 ANSI 转义序列，因此该值只是尽力而为的检测结果。

不同终端的实际转义序列支持情况可能有所不同，有些终端支持的转义序列比其他终端更多，甚至有些终端对同一转义序列的处理行为也不尽相同。

ANSI 颜色选择通常是受支持的。

目前，如果 `TERM` 环境变量包含字符串 `xterm`，则视为支持 ANSI 转义序列的依据。在 Windows 上，只有 v.1511（"TH2"，操作系统内部版本 10586）之后的 Windows 10 版本才会被检测为支持 ANSI 转义序列的输出，只有 v.1607（"周年更新"，操作系统内部版本 14393）之后的版本才会被检测为支持 ANSI 转义序列的输入。

### terminalColumns

无设置器（setter）
终端的列数。

如果 stdout 没有连接终端，则会抛出 [StdoutException]。更多信息请参阅 [hasTerminal]。

### terminalLines

无设置器（setter）
终端的行数。

如果 stdout 没有连接终端，则会抛出 [StdoutException]。更多信息请参阅 [hasTerminal]。
