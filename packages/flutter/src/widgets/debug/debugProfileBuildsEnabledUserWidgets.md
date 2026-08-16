---
title: debugProfileBuildsEnabledUserWidgets
slug: debugProfileBuildsEnabledUserWidgets-variable
---

为每个被构建的用户创建 [Widget] 添加 [Timeline] 事件。

用户创建的 [Widget] 是指在根库中构造的任意 [Widget]。[Widget] 常常包含在库内部构造的子 [Widget]（例如 [TextButton] 拥有一个 [RichText] 子组件）。启用此标志后，这些子组件的时间线事件会被省略。这对任意 [Widget] 都适用，而不仅限于在根库中声明的那些。

另请参阅：

- [debugProfileBuildsEnabled]，功能类似，但会为每个组件都显示事件，开销更高。
- [debugEnhanceBuildTimelineArguments]，为追踪信息添加与 [Widget] 构建相关的调试信息。
