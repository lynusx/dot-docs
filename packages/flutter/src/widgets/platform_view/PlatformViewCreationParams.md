---
title: PlatformViewCreationParams
slug: PlatformViewCreationParams-class
---

用于创建 [PlatformViewController] 的参数。

另请参阅：

- [CreatePlatformViewCallback]：使用此对象来创建一个 [PlatformViewController]。

## 实例属性

### id

新平台视图的唯一标识符。

[PlatformViewController.viewId] 应与此 id 一致。

### onFocusChanged

当平台视图的焦点在平台侧发生变化时调用的回调。

平台视图获得焦点时该值为 true，失去焦点时为 false。

### onPlatformViewCreated

平台视图创建完成后调用的回调。

### viewType

要嵌入的平台视图类型的唯一标识符。

此 viewType 用于告知平台应将哪种类型的视图与 [id] 相关联。
