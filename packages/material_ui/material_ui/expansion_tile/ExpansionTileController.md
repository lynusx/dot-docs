---
title: ExpansionTileController
slug: ExpansionTileController-typedef
---

```dart
@Deprecated(
  'Use ExpansibleController instead. '
  'This feature was deprecated after v3.31.0-0.1.pre.',
)
typedef ExpansionTileController = ExpansibleController
```

用于控制单个 [ExpansionTile] 的展开/折叠状态。

以编程方式展开或折叠 [ExpansionTile] 会很有用，例如根据系统事件重新配置已有的 ExpansionTile。要实现这一点，可以创建一个 [ExpansionTile]，并为其指定一个由有状态组件持有的 [ExpansionTileController]，或者使用 [ExpansibleController.of] 查找该 tile 自动创建的 [ExpansionTileController]。

<callout-box>

[ExpansibleController.of] 函数的典型用法是在 [ExpansionTile] 的后代组件的 `build` 方法中调用它。

当 [ExpansionTile] 与引用该控制器的回调是在同一个 `build` 函数中创建时，`build` 函数的 `context` 参数就无法用来查找 [ExpansionTileController]（因为它在组件树中位于被返回组件的"上方"）。遇到这种情况，可以添加一个 [Builder] 组件，它会提供一个新的作用域，其 [BuildContext] 位于 [ExpansionTile] 的"下方"：

{@macro material_ui.dartpad_guide}

{@example /example/lib/expansion_tile/expansion_tile.1.dart#body}

</callout-box>

更高效的解决方案是将 build 函数拆分成多个组件。这样会引入一个新的上下文，可以从中获取 [ExpansionTileController]。采用这种方式时，会有一个外层组件负责创建 [ExpansionTile]，并在其中填充新的内层组件实例，然后在这些内层组件中使用 `ExpansionTileController.of`。

[ExpansibleController.expand] 和 [ExpansibleController.collapse] 方法会导致 [ExpansionTile] 重建，因此不能在 build 方法中调用它们。

当不再需要 [ExpansionTileController] 时，请记得释放它。这能确保丢弃该对象所使用的所有资源。
