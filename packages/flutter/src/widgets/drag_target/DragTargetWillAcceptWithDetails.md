---
title: DragTargetWillAcceptWithDetails
slug: DragTargetWillAcceptWithDetails-typedef
---

```dart
typedef DragTargetWillAcceptWithDetails<T> =
    bool Function(DragTargetDetails<T> details)
```

根据提供的信息，判断给定数据是否会被某个 [DragTarget] 接受的回调签名。

由 [DragTarget.onWillAcceptWithDetails] 使用。
