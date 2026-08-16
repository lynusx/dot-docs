---
title: RenderConstrainedLayoutBuilder
slug: RenderConstrainedLayoutBuilder-typedef
---

```dart
typedef RenderConstrainedLayoutBuilder<
  LayoutInfoType,
  ChildType extends RenderObject
> = RenderAbstractLayoutBuilderMixin<LayoutInfoType, ChildType>
```

用于由 [AbstractLayoutBuilder] 创建、且拥有相同 `LayoutInfoType` 的 [RenderObject] 的通用 mixin。

请改用 [RenderAbstractLayoutBuilderMixin]，它取代了这个 mixin。
