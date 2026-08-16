---
title: SliverEnsureSemantics
slug: SliverEnsureSemantics-class
---

一个确保其 sliver 子组件被包含在语义树中的 sliver。

该 sliver 确保在构建语义树时，其子 sliver 仍然会被 [RenderViewport] 访问，并且在其位于当前视口和缓存范围之外时，不会被 [RenderViewport] 从语义树中裁剪掉。

如果子 sliver 的 [RenderSliver] 没有提供有效的 [RenderSliver.semanticBounds]，该子 sliver 仍可能被排除在语义树之外。该 sliver 并不保证其子 sliver 一定会被布局。

在 [CustomScrollView] 中，将 [SliverEnsureSemantics] 放置在像 [SliverList] 这样懒加载构建子组件的 sliver 之后时需要格外小心。懒加载的 sliver 可能会在 [SliverEnsureSemantics] 组件之前低估可滚动内容的总大小（滚动范围）。这种不准确会给依赖正确滚动范围才能正常导航的辅助技术（例如屏幕阅读器）带来问题，它们可能无法准确滚动到被 [SliverEnsureSemantics] 包裹的内容。

为避免这一潜在问题，并确保滚动范围能被准确计算到该 sliver 为止，建议使用能够预先精确确定其范围的 sliver。可以考虑使用 [SliverFixedExtentList]、[SliverVariedExtentList] 或 [SliverPrototypeExtentList] 来代替 [SliverList]。如果使用 [SliverGrid]，请确保它采用了诸如 [SliverGridDelegateWithFixedCrossAxisCount] 或 [SliverGridDelegateWithMaxCrossAxisExtent] 之类的委托。使用这些替代方案可以保证准确获知可滚动区域的大小，从而使辅助技术能够与 [SliverEnsureSemantics] 正常配合工作。

{@tool dartpad}
此示例展示了如何使用 [SliverEnsureSemantics]，使某些标题和列表在位于当前视口和缓存范围之外时，仍能被辅助技术所访问。

** See code in examples/api/lib/widgets/sliver/sliver_ensure_semantics.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const SliverEnsureSemantics({Key? key, required Widget sliver})
```

创建一个确保其 sliver 子组件被包含在语义树中的 sliver。
