---
title: RenderSliverOffstage
slug: RenderSliverOffstage-class
---

对 Sliver 子组件进行布局，就像它位于树中一样，但不绘制任何内容，不使 Sliver 子组件可用于命中测试，也不在父级中占用任何空间。

## 构造函数

### new

```dart
RenderSliverOffstage({bool offstage = true, RenderSliver? sliver})
```

创建一个离屏（offstage）渲染对象。

## 实例属性

### offstage

无设置器（setter）
Sliver 子组件是否对树的其余部分隐藏。

如果为 true，则对 Sliver 子组件进行布局，就像它位于树中一样，但不绘制任何内容，不使其可用于命中测试，也不在父级中占用任何空间。

如果为 false，则 Sliver 子组件会正常包含在树中。
