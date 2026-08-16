---
title: SliverOffstage
slug: SliverOffstage-class
---

一个像 sliver 子组件位于树中一样对其进行布局，但不进行任何绘制、不让该子组件参与命中测试、也不在父组件中占用任何空间的 sliver。

无论动画最终是否可见，在幕后（offstage）的 sliver 子组件中，动画仍会继续运行，因此仍会消耗电量和 CPU 时间。

若要在不需要某个 sliver 组件时将其从视图中隐藏，比起将其保留在 [Offstage] 子树中，更推荐将该组件彻底从树中移除。

另请参阅：

- [Offstage]：适用于盒模型的等效组件。

## 构造函数

### new

```dart
const SliverOffstage({Key? key, bool offstage = true, Widget? sliver})
```

创建一个在视觉上隐藏其 sliver 子组件的 sliver。

## 实例属性

### offstage

该 sliver 子组件是否对树中其余部分隐藏。

如果为 true，该 sliver 子组件会像位于树中一样被布局，但不进行任何绘制、不参与命中测试、也不在父组件中占用任何空间。

如果为 false，该 sliver 子组件会正常包含在树中。
