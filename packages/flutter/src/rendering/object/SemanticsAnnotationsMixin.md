---
title: SemanticsAnnotationsMixin
slug: SemanticsAnnotationsMixin-mixin
---

A mixin for [RenderObject]s that want to annotate the [SemanticsNode] for their subtree.

## 实例属性

### blockUserActions
no setter
Whether to block user interactions for the semantics subtree.

Setting this true prevents user from activating pointer related [SemanticsAction]s, such as [SemanticsAction.tap] or [SemanticsAction.longPress].

### container
no setter
If 'container' is true, this [RenderObject] will introduce a new node in the semantics tree. Otherwise, the semantics will be merged with the semantics of any ancestors.

Whether descendants of this [RenderObject] can add their semantic information to the [SemanticsNode] introduced by this configuration is controlled by [explicitChildNodes].

### excludeSemantics
no setter
Whether descendants of this [RenderObject] should have their semantic information ignored.

When this flag is set to true, all child semantics nodes are ignored. This can be used as a convenience for cases where a child is wrapped in an [ExcludeSemantics] widget and then another [Semantics] widget.

### explicitChildNodes
no setter
Whether descendants of this [RenderObject] are allowed to add semantic information to the [SemanticsNode] annotated by this widget.

When set to false descendants are allowed to annotate [SemanticsNode]s of their parent with the semantic information they want to contribute to the semantic tree. When set to true the only way for descendants to contribute semantic information to the semantic tree is to introduce new explicit [SemanticsNode]s to the tree.

This setting is often used in combination with [SemanticsConfiguration.isSemanticBoundary] to create semantic boundaries that are either writable or not for children.

### localeForSubtree
no setter
The [Locale] for the semantics subtree.

Setting this to null will inherit locale from ancestor semantics node.

### properties
no setter
All of the [SemanticsProperties] for this [SemanticsAnnotationsMixin].

### textDirection
no setter
If non-null, sets the [SemanticsNode.textDirection] semantic to the given value.

This must not be null if [SemanticsProperties.attributedLabel], [SemanticsProperties.attributedHint], [SemanticsProperties.attributedValue], [SemanticsProperties.attributedIncreasedValue], or [SemanticsProperties.attributedDecreasedValue] are not null.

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

Initializes the semantics annotations for this mixin.

