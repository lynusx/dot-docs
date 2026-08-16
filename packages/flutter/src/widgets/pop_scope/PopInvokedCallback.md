---
title: PopInvokedCallback
slug: PopInvokedCallback-typedef
---

```dart
@Deprecated(
  'Use PopInvokedWithResultCallback instead. '
  'This feature was deprecated after v3.22.0-12.0.pre.',
)
typedef PopInvokedCallback = void Function(bool didPop)
```

用于告知某次导航 pop 已被触发（无论是否处理成功）的回调类型。

接受一个 didPop 布尔值，表示返回导航是否成功。
