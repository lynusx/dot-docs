---
title: debugMaybeDispatchDisposed
slug: debugMaybeDispatchDisposed-function
---

```dart
bool debugMaybeDispatchDisposed(Object object)
```

If memory allocations tracking is enabled, dispatch object disposal.

Should be called only from within an assert.

Returns true to make it easier to be wrapped into `assert`.

