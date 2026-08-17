---
title: SliverHitTest
slug: SliverHitTest-typedef
---

```dart
typedef SliverHitTest =
    bool Function(
      SliverHitTestResult result, {
      required double mainAxisPosition,
      required double crossAxisPosition,
    })
```

对 [RenderSliver] 进行命中测试的方法签名。

由 [SliverHitTestResult.addWithAxisOffset] 使用，对 [RenderSliver] 子级进行命中测试。

另请参阅：

- [RenderSliver.hitTest]，其中详细说明了对 [RenderSliver] 进行命中测试的更多细节。
