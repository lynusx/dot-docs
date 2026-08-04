---
title: ChildSemanticsConfigurationsResult
slug: ChildSemanticsConfigurationsResult-class
---

The result that contains the arrangement for the child [SemanticsConfiguration]s.

When the [PipelineOwner] builds the semantics tree, it uses the returned [ChildSemanticsConfigurationsResult] from [SemanticsConfiguration.childConfigurationsDelegate] to decide how semantics nodes should form.

Use [ChildSemanticsConfigurationsResultBuilder] to build the result.

## 实例属性

### mergeUp
Returns the [SemanticsConfiguration]s that are supposed to be merged into the parent semantics node.

[SemanticsConfiguration]s that are either semantics boundaries or are conflicting with other [SemanticsConfiguration]s will form explicit semantics nodes. All others will be merged into the parent.

### siblingMergeGroups
The groups of child semantics configurations that want to merge together and form a sibling [SemanticsNode].

All the [SemanticsConfiguration]s in a given group that are either semantics boundaries or are conflicting with other [SemanticsConfiguration]s of the same group will be excluded from the sibling merge group and form independent semantics nodes as usual.

The result [SemanticsNode]s from the merges are attached as the sibling nodes of the immediate parent semantics node. For example, a `RenderObjectA` has a rendering child, `RenderObjectB`. If both of them form their own semantics nodes, `SemanticsNodeA` and `SemanticsNodeB`, any semantics node created from sibling merge groups of `RenderObjectB` will be attach to `SemanticsNodeA` as a sibling of `SemanticsNodeB`.

