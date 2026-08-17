---
title: UntilPredicate
slug: UntilPredicate-typedef
---

```dart
typedef UntilPredicate = bool Function(int offset, bool forward)
```

谓词（predicate）的函数签名，接收一个指向 UTF-16 字符串内部的偏移量，以及一个表示搜索方向的布尔值。

