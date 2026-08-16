---
title: PopInvokedWithResultCallback
slug: PopInvokedWithResultCallback-typedef
---

```dart
typedef PopInvokedWithResultCallback<T> = void Function(bool didPop, T? result)
```

一种回调类型,用于告知已发起了一次导航弹出（pop）操作,无论该操作是否成功处理。

接受一个 didPop 布尔值,表示返回导航是否成功。

`result` 包含弹出操作的结果。
