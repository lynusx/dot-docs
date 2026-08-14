---
title: debugMaybeDispatchDisposed
slug: debugMaybeDispatchDisposed-function
---

```dart
bool debugMaybeDispatchDisposed(Object object)
```

若内存分配跟踪已启用，则派发对象销毁事件。

只应在 assert 内部调用。

返回 true，以便更容易将其包装进 `assert` 中。
