---
title: ChildSemanticsConfigurationsDelegate
slug: ChildSemanticsConfigurationsDelegate-typedef
---

```dart
typedef ChildSemanticsConfigurationsDelegate =
    ChildSemanticsConfigurationsResult Function(List<SemanticsConfiguration>)
```

[SemanticsConfiguration.childConfigurationsDelegate] 的签名。

输入列表包含渲染子节点希望向上合并的所有 [SemanticsConfiguration]。可以用 [SemanticsTag] 标记某个渲染子节点，再通过 [SemanticsConfiguration.tagsChildrenWith] 查找其 [SemanticsConfiguration]。

返回值表示这些配置的排列方式，包括哪些配置继续向上合并，哪些配置组成兄弟合并组。

使用 [ChildSemanticsConfigurationsResultBuilder] 生成返回值。

