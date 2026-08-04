---
title: LayerLink
slug: LayerLink-class
---

An object that a [LeaderLayer] can register with.

An instance of this class should be provided as the [LeaderLayer.link] and the [FollowerLayer.link] properties to cause the [FollowerLayer] to follow the [LeaderLayer].

See also:

- [CompositedTransformTarget], the widget that creates a [LeaderLayer].
- [CompositedTransformFollower], the widget that creates a [FollowerLayer].
- [RenderLeaderLayer] and [RenderFollowerLayer], the corresponding render objects.

## 实例属性

### leader
no setter
The [LeaderLayer] connected to this link.

### leaderSize
The total size of the content of the connected [LeaderLayer].

Generally this should be set by the [RenderObject] that paints on the registered [LeaderLayer] (for instance a [RenderLeaderLayer] that shares this link with its followers). This size may be outdated before and during layout.

