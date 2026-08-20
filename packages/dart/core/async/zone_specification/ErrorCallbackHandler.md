---
title: ErrorCallbackHandler
slug: ErrorCallbackHandler-typedef
---

```dart
typedef ErrorCallbackHandler =
    AsyncError? Function(
      Zone self,
      ZoneDelegate parent,
      Zone zone,
      Object error,
      StackTrace? stackTrace,
    )
```

自定义 [Zone.errorCallback] 实现函数的类型。

用作 [ZoneSpecification.errorCallback]，以定制新 zone 的行为。

[error] 和 [stackTrace] 是传递给 [zone] 的 [Zone.errorCallback] 的错误和堆栈跟踪。

当一个同步错误变为异步错误时，该函数会被调用——比如错误被捕获（例如 `Future.then` 回调抛出错误），或者以编程方式创建异步错误时（例如使用 `Future.error` 或 `Completer.complete`）。

如果该函数不想替换错误或堆栈跟踪，只需返回 `parent.errorCallback(zone, error, stackTrace)`，把拦截的机会留给父 zone。

如果该函数确实想用 `error2` 和 `stackTrace2` 之类的值替换错误和/或堆栈跟踪，仍应允许父 zone 拦截这些错误，例如：

```dart
  return parent.errorCallback(zone, error, stackTrace) ??
      AsyncError(error, stackTrace);
```

如果原始错误和堆栈跟踪保持不变，该函数返回 `null`（这样可以避免在最常见的情况下产生任何分配）；否则返回一个包含替换错误和堆栈跟踪的 [AsyncError]，该替换值将取代原始值作为异步错误使用。

[self] 是注册该处理函数所在的 [Zone]，[parent] 委托转发给 [self] 父 zone 的处理函数，[zone] 是发生未捕获错误的当前 zone，该 zone 会以 [self] 作为其祖先 zone。

错误回调处理函数**不得**抛出异常。

该函数只能通过 [self]、[parent] 或 [zone] 访问与 zone 相关的功能，不应依赖当前 zone（[Zone.current]）。
