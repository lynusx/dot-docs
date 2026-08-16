---
title: RawMenuAnchorOverlayBuilder
slug: RawMenuAnchorOverlayBuilder-typedef
---

```dart
typedef RawMenuAnchorOverlayBuilder =
    Widget Function(BuildContext context, RawMenuOverlayInfo info)
```

[RawMenuAnchor.overlayBuilder] 所使用的构建器函数签名，用于构建菜单的浮层。

`context` 是构建该浮层所在的构建上下文。

`info` 描述了锚点的 [Rect]、浮层的 [Size]、菜单系统各成员所使用的 [TapRegion.groupId]，以及传给 [MenuController.open] 的 `position` 参数。
