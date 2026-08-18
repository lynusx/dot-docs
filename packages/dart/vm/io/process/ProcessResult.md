---
title: ProcessResult
slug: ProcessResult-class
---

The result of running a non-interactive process started with [Process.run] or [Process.runSync].

## 实例属性

### exitCode

Exit code for the process.

See [Process.exitCode] for more information in the exit code value.

### pid

Process id of the process.

### stderr

Standard error from the process.

The value used for the `stderrEncoding` argument to [Process.run] determines the type. If `null` was used, this value is of type [Uint8List] otherwise it is of type [String].

### stdout

Standard output from the process.

The value used for the `stdoutEncoding` argument to [Process.run] determines the type. If `null` was used, this value is of type [Uint8List] otherwise it is of type `String`.
