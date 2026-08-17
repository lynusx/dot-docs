---
title: ChildSemanticsConfigurationsResult
slug: ChildSemanticsConfigurationsResult-class
---

包含子级 [SemanticsConfiguration] 排列方式的结果。

当 [PipelineOwner] 构建语义树时，会使用 [SemanticsConfiguration.childConfigurationsDelegate] 返回的 [ChildSemanticsConfigurationsResult] 来决定语义节点应如何形成。

使用 [ChildSemanticsConfigurationsResultBuilder] 构建该结果。

## 实例属性

### mergeUp

返回应合并到父语义节点中的 [SemanticsConfiguration]。

属于语义边界或与其他 [SemanticsConfiguration] 冲突的 [SemanticsConfiguration] 将形成显式的语义节点，其余的都会合并到父节点中。

### siblingMergeGroups

希望合并在一起并组成兄弟 [SemanticsNode] 的子语义配置分组。

给定分组中，属于语义边界或与同组其他 [SemanticsConfiguration] 冲突的 [SemanticsConfiguration] 都会被排除在该兄弟合并组之外，并照常形成独立的语义节点。

合并产生的 [SemanticsNode] 会作为直接父语义节点的兄弟节点被附加上去。例如，`RenderObjectA` 有一个渲染子节点 `RenderObjectB`。如果两者都各自形成了自己的语义节点 `SemanticsNodeA` 和 `SemanticsNodeB`，那么由 `RenderObjectB` 的兄弟合并组创建的任何语义节点，都会作为 `SemanticsNodeB` 的兄弟节点附加到 `SemanticsNodeA` 上。
