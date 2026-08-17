---
title: MainAxisAlignment
slug: MainAxisAlignment-enum
---

在弹性布局（flex layout）中，子组件应如何沿主轴（main axis）排列。

另请参阅：

- [Column]、[Row] 和 [Flex]，弹性组件。
- [RenderFlex]，弹性渲染对象。

## 枚举值

### start

将子组件尽可能靠近主轴的起始位置放置。

如果此值用于水平方向，则必须有可用的 [TextDirection] 来确定起始位置是左侧还是右侧。

如果此值用于垂直方向，则必须有可用的 [VerticalDirection] 来确定起始位置是顶部还是底部。

### end

将子组件尽可能靠近主轴的末端放置。

如果此值用于水平方向，则必须有可用的 [TextDirection] 来确定末端位置是左侧还是右侧。

如果此值用于垂直方向，则必须有可用的 [VerticalDirection] 来确定末端位置是顶部还是底部。

### center

将子组件尽可能靠近主轴中点放置。

### spaceBetween

将剩余空间均匀分布在各子组件之间。

### spaceAround

将剩余空间均匀分布在各子组件之间，并在第一个和最后一个子组件的前后各留出该间距的一半。

### spaceEvenly

将剩余空间均匀分布在各子组件之间，以及第一个子组件之前和最后一个子组件之后。
