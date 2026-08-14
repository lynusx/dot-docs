---
title: AsyncCallback
slug: AsyncCallback-typedef
---

```dart
typedef AsyncCallback = Future<void> Function()
```

不接受任何参数、也不返回数据，但会返回一个 [Future] 以表示其工作何时完成的回调函数签名。

另请参阅：

- [VoidCallback]，此签名的同步版本。
- [AsyncValueGetter]，异步获取器（getter）的函数签名。
- [AsyncValueSetter]，异步设置器（setter）的函数签名。
