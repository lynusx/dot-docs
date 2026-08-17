---
title: PersistentHeaderShowOnScreenConfiguration
slug: PersistentHeaderShowOnScreenConfiguration-class
---

{@template flutter.rendering.PersistentHeaderShowOnScreenConfiguration}
指定固定页眉或浮动页眉应如何响应 [RenderObject.showOnScreen] 调用。
{@endtemplate}

## 构造函数

### new

```dart
const PersistentHeaderShowOnScreenConfiguration({
  double minShowOnScreenExtent = double.negativeInfinity,
  double maxShowOnScreenExtent = double.infinity,
})
```

创建一个对象，用于指定固定或浮动的持久页眉在响应 [RenderObject.showOnScreen] 调用时应有的行为。

## 实例属性

### maxShowOnScreenExtent

在响应 [RenderObject.showOnScreen] 调用时，浮动页眉在其 [RenderSliverPersistentHeader.maxExtent] 之外，在主轴方向上能扩展到的最大尺寸。

当浮动的持久页眉被要求在屏幕上显示某个 [Rect] 时，它可能会扩展自身以容纳该 [Rect]。允许这种扩展达到的最大范围是 [RenderSliverPersistentHeader.maxExtent] 与 [maxShowOnScreenExtent] 两者中较小的一个。如果持久页眉当前的尺寸已经大于该最大范围，则会保持不变。

可以将此参数设置为持久页眉的 `minExtent`（或 `double.negativeInfinity`），这样在其上调用 [RenderObject.showOnScreen] 时，持久页眉将永远不会尝试扩展。

默认值为 [double.infinity]，必须大于或等于 [minShowOnScreenExtent]。仅当持久页眉是浮动页眉时才有效。

### minShowOnScreenExtent

在响应 [RenderObject.showOnScreen] 调用时，浮动页眉在其 [RenderSliverPersistentHeader.minExtent] 之外，在主轴方向上能扩展到的最小尺寸。

当浮动的持久页眉被要求在屏幕上显示某个 [Rect] 时，它可能会扩展自身以容纳该 [Rect]。允许这种扩展达到的最小范围是 [RenderSliverPersistentHeader.minExtent] 与 [minShowOnScreenExtent] 两者中较大的一个。如果持久页眉当前的尺寸已经大于该最大范围，则会保持不变。

可以将此参数设置为持久页眉的 `maxExtent`（或 `double.infinity`），这样在其上调用 [RenderObject.showOnScreen] 时，持久页眉将始终尝试扩展。

默认值为 [double.negativeInfinity]，必须小于或等于 [maxShowOnScreenExtent]。仅当持久页眉是浮动页眉时才有效。
