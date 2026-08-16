---
title: HeroMode
slug: HeroMode-class
---

在部件子树中启用或禁用 [Hero]。

{@youtube 560 315 https://www.youtube.com/watch?v=AaIASk2u1C0}

当 [enabled] 为 false 时，该子树中所有的 [Hero] 组件都不会参与 hero 动画。

当 [enabled] 为 true（默认值）时，[Hero] 组件可以照常参与 hero 动画。

## 构造函数

### new

```dart
const HeroMode({Key? key, required Widget child, bool enabled = true})
```

创建一个用于启用或禁用 [Hero] 的组件。

## 实例属性

### child

要放置在 [HeroMode] 内部的子树。

### enabled

该子树中是否启用了 [Hero]。

如果此属性为 false，该子树中的 [Hero] 在路由切换时不会产生动画。否则，它们会照常产生动画。

默认值为 true。
