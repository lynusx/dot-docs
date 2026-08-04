---
title: ChildSemanticsConfigurationsResultBuilder
slug: ChildSemanticsConfigurationsResultBuilder-class
---

The builder to build a [ChildSemanticsConfigurationsResult] based on its annotations.

To use this builder, one can use [markAsMergeUp] and [markAsSiblingMergeGroup] to annotate the arrangement of [SemanticsConfiguration]s. Once all the configs are annotated, use [build] to generate the [ChildSemanticsConfigurationsResult].

## 构造函数

### new

```dart
ChildSemanticsConfigurationsResultBuilder()
```

Creates a [ChildSemanticsConfigurationsResultBuilder].

## 实例方法

### build

```dart
ChildSemanticsConfigurationsResult build()
```

Builds a [ChildSemanticsConfigurationsResult] contains the arrangement.

### markAsMergeUp

```dart
void markAsMergeUp(SemanticsConfiguration config)
```

Marks the [SemanticsConfiguration] to be merged into the parent semantics node.

The [SemanticsConfiguration] will be added to the [ChildSemanticsConfigurationsResult.mergeUp] that this builder builds.

### markAsSiblingMergeGroup

```dart
void markAsSiblingMergeGroup(List<SemanticsConfiguration> configs)
```

Marks a group of [SemanticsConfiguration]s to merge together and form a sibling [SemanticsNode].

The group of [SemanticsConfiguration]s will be added to the [ChildSemanticsConfigurationsResult.siblingMergeGroups] that this builder builds.

