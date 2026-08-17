---
title: BoxHitTestWithOutOfBandPosition
slug: BoxHitTestWithOutOfBandPosition-typedef
---

```dart
typedef BoxHitTestWithOutOfBandPosition =
    bool Function(BoxHitTestResult result)
```

对带有手动管理位置（即带外传递的位置）的 [RenderBox] 进行命中测试的方法签名。

由 [RenderSliverSingleBoxAdapter.hitTestBoxChild] 用于对 [RenderSliver] 的 [RenderBox] 子级进行命中测试。

另请参阅：

- [RenderBox.hitTest]，其中记录了有关 [RenderBox] 命中测试的更多细节。
</content>
