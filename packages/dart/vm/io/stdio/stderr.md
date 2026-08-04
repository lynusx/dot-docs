---
title: stderr
slug: stderr-function
---

```dart
Stdout stderr()
```

The standard output stream of errors written by this program.

The `addError` API is inherited from  `StreamSink` and calling it will result in an unhandled asynchronous error unless there is an error handler on `done`.

