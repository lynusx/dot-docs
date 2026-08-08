---
title: exitCode
slug: exitCode-function
---

### set

```dart
void exitCode(int code)
```

Set the global exit code for the Dart VM.

The exit code is global for the Dart VM and the last assignment to exitCode from any isolate determines the exit code of the Dart VM on normal termination.

Default value is `0`.

See [exit] for more information on how to chose a value for the exit code.

### get

```dart
int exitCode()
```

Get the global exit code for the Dart VM.

The exit code is global for the Dart VM and the last assignment to exitCode from any isolate determines the exit code of the Dart VM on normal termination.

See [exit] for more information on how to chose a value for the exit code.
