---
title: RenderAnimatedOpacityMixin
slug: RenderAnimatedOpacityMixin-mixin
---

[RenderAnimatedOpacity] 和 [RenderSliverAnimatedOpacity] 的实现。

此混入使透明度动画的逻辑可以用于不同的布局模型，例如 [RenderAnimatedOpacity] 将其用于 [RenderBox]，而 [RenderSliverAnimatedOpacity] 将其用于 [RenderSliver]。

## 实例属性

### alwaysIncludeSemantics

无设置器
无论透明度如何，是否都包含子组件的语义信息。

如果为 false，当 [opacity] 为 0.0 时会排除语义信息。

默认值为 false。

在该值被设置之前，无法读取此获取器。它应由包含此混入的类的构造函数负责设置。

### opacity

无设置器
驱动此渲染对象透明度的动画。

透明度为 1.0 表示完全不透明；透明度为 0.0 表示完全透明（即不可见）。

如果想以静态方式（非动画方式）更改子组件的透明度，请改用 [RenderOpacity]。

在该值被设置之前，无法读取此获取器。它应由包含此混入的类的构造函数负责设置。
