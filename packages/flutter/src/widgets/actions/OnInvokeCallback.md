---
title: OnInvokeCallback
slug: OnInvokeCallback-typedef
---

```dart
typedef OnInvokeCallback<T extends Intent> = Object? Function(T intent)
```

[CallbackAction.onInvoke] 所接受的回调的签名。

这类回调就是 [Action.invoke] 的具体实现：返回值就是 [Action.invoke] 的返回值，参数就是传给 [Action.invoke] 的意图，以此类推。
