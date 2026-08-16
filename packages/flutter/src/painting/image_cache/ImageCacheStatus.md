---
title: ImageCacheStatus
slug: ImageCacheStatus-class
---

描述 [ImageCache] 如何追踪某个图片的相关信息。

[pending]（待定）图片是指尚未完成加载的图片。如果有对象正在监听它，它也可能同时被追踪为 [live]（活跃）状态。

[keepAlive]（保活）图片是指正被缓存持有的图片，缓存使用最近最少使用（LRU）语义来决定何时淘汰某个图片。这些图片会根据 [ImageCache.maximumSizeBytes] 和 [ImageCache.maximumSize] 被淘汰。此类图片可能是 [live] 状态，但不会是 [pending] 状态。

[live]（活跃）图片会被持续持有，直到其 [ImageStreamCompleter] 不再有任何监听器为止。此类图片也可能同时处于 [pending] 或 [keepAlive] 状态。

[untracked]（未追踪）图片是指未被缓存的图片。

要获取 [ImageCacheStatus]，请使用 [ImageCache.statusForKey] 或 [ImageProvider.obtainCacheStatus]。

## 实例属性

### keepAlive

已提交给 [ImageCache.putIfAbsent]、已完成加载、符合缓存大小规则、且尚未被淘汰的图片。

只要此类图片尚未根据缓存的大小规则被淘汰，即便 [live] 为 false，它们也会保持存活状态。

### live

已提交给 [ImageCache.putIfAbsent]、且其 [ImageStreamCompleter] 上至少有一个监听器的图片。

如果此类图片符合缓存的大小规则，也可能同时处于 [keepAlive] 状态；如果尚未完成解析，也可能同时处于 [pending] 状态。

### pending

已提交给 [ImageCache.putIfAbsent]、但尚未完成加载的图片。

### tracked

no setter
以某种方式被 [ImageCache] 追踪的图片，无论是 [pending]、[keepAlive] 还是 [live] 状态。

### untracked

no setter
未提交给 [ImageCache.putIfAbsent] 的图片，或已从 [keepAlive] 和 [live] 缓存中被淘汰的图片。
