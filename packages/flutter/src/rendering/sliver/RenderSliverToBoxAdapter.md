---
title: RenderSliverToBoxAdapter
slug: RenderSliverToBoxAdapter-class
---

一个包含单个 [RenderBox] 的 [RenderSliver]。

如果该子级不可见，则不会对其进行布局。它在主轴方向上按子级的首选尺寸确定大小，在交叉轴方向上则施加紧约束，强制其尺寸与视口一致。

另请参阅：

- [RenderSliver]，其中详细说明了 sliver 协议。
- [RenderBox]，其中详细说明了 box 协议。
- [RenderViewport]，它允许将 [RenderSliver] 对象放置在 [RenderBox] 内部（与此类的做法相反）。

## 构造函数

### new

```dart
RenderSliverToBoxAdapter({RenderBox? child})
```

创建一个包裹 [RenderBox] 的 [RenderSliver]。
