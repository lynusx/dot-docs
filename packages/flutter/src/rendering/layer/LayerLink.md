---
title: LayerLink
slug: LayerLink-class
---

一个可供 [LeaderLayer] 注册的对象。

应该将此类的一个实例同时作为 [LeaderLayer.link] 和 [FollowerLayer.link] 属性提供，从而使 [FollowerLayer] 跟随该 [LeaderLayer]。

另请参阅：

- [CompositedTransformTarget]，创建 [LeaderLayer] 的组件。
- [CompositedTransformFollower]，创建 [FollowerLayer] 的组件。
- [RenderLeaderLayer] 和 [RenderFollowerLayer]，对应的渲染对象。

## 实例属性

### leader

no setter
连接到此链接的 [LeaderLayer]。

### leaderSize

所连接的 [LeaderLayer] 内容的总大小。

通常应由绘制在被注册的 [LeaderLayer] 上的 [RenderObject]（例如与其跟随者共享此链接的 [RenderLeaderLayer]）来设置此值。在布局之前及布局过程中，此大小可能已经过时。
