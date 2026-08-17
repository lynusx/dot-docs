---
title: ChildSemanticsConfigurationsResultBuilder
slug: ChildSemanticsConfigurationsResultBuilder-class
---

根据其标注构建 [ChildSemanticsConfigurationsResult] 的构建器。

要使用此构建器，可以使用 [markAsMergeUp] 和 [markAsSiblingMergeGroup] 来标注 [SemanticsConfiguration] 的排列方式。所有配置都标注完成后，使用 [build] 生成 [ChildSemanticsConfigurationsResult]。

## 构造函数

### new

```dart
ChildSemanticsConfigurationsResultBuilder()
```

创建一个 [ChildSemanticsConfigurationsResultBuilder]。

## 实例方法

### build

```dart
ChildSemanticsConfigurationsResult build()
```

构建一个包含该排列方式的 [ChildSemanticsConfigurationsResult]。

### markAsMergeUp

```dart
void markAsMergeUp(SemanticsConfiguration config)
```

将 [SemanticsConfiguration] 标记为应合并到父语义节点中。

此 [SemanticsConfiguration] 会被添加到此构建器所构建的 [ChildSemanticsConfigurationsResult.mergeUp] 中。

### markAsSiblingMergeGroup

```dart
void markAsSiblingMergeGroup(List<SemanticsConfiguration> configs)
```

将一组 [SemanticsConfiguration] 标记为应合并在一起并组成兄弟 [SemanticsNode]。

此 [SemanticsConfiguration] 分组会被添加到此构建器所构建的 [ChildSemanticsConfigurationsResult.siblingMergeGroups] 中。

