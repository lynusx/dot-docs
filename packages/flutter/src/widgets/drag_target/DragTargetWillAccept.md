---
title: DragTargetWillAccept
slug: DragTargetWillAccept-typedef
---

```dart
typedef DragTargetWillAccept<T> = bool Function(T? data)
```

用于判断给定数据是否会被某个 [DragTarget] 接受的回调签名。

由 [DragTarget.onWillAccept] 使用。
