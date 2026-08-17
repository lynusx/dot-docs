---
title: RenderLeaderLayer
slug: RenderLeaderLayer-class
---

为 [RenderFollowerLayer] 提供一个锚点。

另请参阅：

- [CompositedTransformTarget]，对应的组件。
- [LeaderLayer]，此渲染对象所创建的图层。

## 构造函数

### new

```dart
RenderLeaderLayer({required LayerLink link, RenderBox? child})
```

创建一个使用 [LeaderLayer] 的渲染对象。

## 实例属性

### link

无设置器
将此 [RenderLeaderLayer] 与一个或多个 [RenderFollowerLayer] 连接起来的链接对象。

该对象不得与另一个同样正在绘制的 [RenderLeaderLayer] 相关联。
