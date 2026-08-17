---
title: RenderProxyBoxMixin
slug: RenderProxyBoxMixin-mixin
---

[RenderProxyBox] 的实现。

在需要 [RenderProxyBox] 的代理行为、但继承自 [RenderProxyBox] 不切实际的场景下（例如你想继承自另一个类），可以使用此混入。

如果某个类已经继承自 [RenderProxyBox] 且同时使用了此混入，可以放心删除对该混入的使用。

## 实例方法

### computeSizeForNoChild

```dart
Size computeSizeForNoChild(BoxConstraints constraints)
```

计算 [RenderProxyBox] 在给定的 [BoxConstraints] 下、没有子组件时应具有的尺寸。
