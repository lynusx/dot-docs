---
title: ProcessResult
slug: ProcessResult-class
---

通过 [Process.run] 或 [Process.runSync] 启动的非交互式进程的运行结果。

## 实例属性

### exitCode

进程的退出码。

有关退出码取值的更多信息，请参阅 [Process.exitCode]。

### pid

进程的进程 ID。

### stderr

进程的标准错误输出。

该值的类型取决于传给 [Process.run] 的 `stderrEncoding` 参数：如果使用了 `null`，则该值为 [Uint8List] 类型，否则为 [String] 类型。

### stdout

进程的标准输出。

该值的类型取决于传给 [Process.run] 的 `stdoutEncoding` 参数：如果使用了 `null`，则该值为 [Uint8List] 类型，否则为 `String` 类型。
