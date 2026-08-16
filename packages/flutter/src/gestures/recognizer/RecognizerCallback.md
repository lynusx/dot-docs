---
title: RecognizerCallback
slug: RecognizerCallback-typedef
---

```dart
typedef RecognizerCallback<T> = T Function()
```

传递给 [GestureRecognizer.invokeCallback] 的回调的通用签名。这使得 [GestureRecognizer.invokeCallback] 机制能够通用地配合返回特定类型对象的匿名函数使用。
