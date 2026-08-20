---
title: AsyncError
slug: AsyncError-class
---

一个错误及其堆栈跟踪。

当错误和堆栈跟踪需要作为单个值处理时使用，例如由 [Zone.errorCallback] 返回时。

## 静态方法

### defaultStackTrace

```dart
StackTrace defaultStackTrace(Object error)
```

某个错误的默认堆栈跟踪。

如果 [error] 是一个 [Error] 且它具有 [Error.stackTrace]，则返回该堆栈跟踪。否则，返回默认堆栈跟踪 [StackTrace.empty]。
