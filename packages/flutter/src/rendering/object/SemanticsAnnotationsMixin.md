---
title: SemanticsAnnotationsMixin
slug: SemanticsAnnotationsMixin-mixin
---

供希望为其子树标注 [SemanticsNode] 的 [RenderObject] 使用的 mixin。

## 实例属性

### blockUserActions

no setter
是否阻止针对该语义子树的用户交互。

将此项设为 true 会阻止用户触发与指针相关的 [SemanticsAction]，例如 [SemanticsAction.tap] 或 [SemanticsAction.longPress]。

### container

no setter
如果 “container” 为 true，则此 [RenderObject] 会在语义树中引入一个新节点。否则，其语义信息会与祖先的语义信息合并。

此 [RenderObject] 的后代能否将其语义信息添加到此配置引入的 [SemanticsNode] 中，由 [explicitChildNodes] 控制。

### excludeSemantics

no setter
此 [RenderObject] 的后代的语义信息是否应被忽略。

当此标志设为 true 时，所有子语义节点都会被忽略。在子组件先被包裹在 [ExcludeSemantics] 组件中、再被包裹在另一个 [Semantics] 组件中的情况下，这可以作为一种便捷方式使用。

### explicitChildNodes

no setter
此 [RenderObject] 的后代是否允许向此组件标注的 [SemanticsNode] 添加语义信息。

设为 false 时，后代可以将自己想贡献给语义树的语义信息标注到其父节点的 [SemanticsNode] 上。设为 true 时，后代唯一能向语义树贡献语义信息的方式，就是向树中引入新的显式 [SemanticsNode]。

此设置通常与 [SemanticsConfiguration.isSemanticBoundary] 结合使用，为子组件创建可写或不可写的语义边界。

### localeForSubtree

no setter
该语义子树的 [Locale]。

将此项设为 null 会从祖先语义节点继承语言环境。

### properties

no setter
此 [SemanticsAnnotationsMixin] 的全部 [SemanticsProperties]。

### textDirection

no setter
如果非空，则将 [SemanticsNode.textDirection] 语义设置为给定值。

如果 [SemanticsProperties.attributedLabel]、[SemanticsProperties.attributedHint]、[SemanticsProperties.attributedValue]、[SemanticsProperties.attributedIncreasedValue] 或 [SemanticsProperties.attributedDecreasedValue] 中有任意一项非空，则此项不得为空。

## 实例方法

### initSemanticsAnnotations

```dart
void initSemanticsAnnotations({
  required SemanticsProperties properties,
  required bool container,
  required bool explicitChildNodes,
  required bool excludeSemantics,
  required bool blockUserActions,
  required Locale? localeForSubtree,
  required TextDirection? textDirection,
})
```

初始化此 mixin 的语义标注。
