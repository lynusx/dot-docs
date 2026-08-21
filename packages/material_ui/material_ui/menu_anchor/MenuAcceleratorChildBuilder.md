---
title: MenuAcceleratorChildBuilder
slug: MenuAcceleratorChildBuilder-typedef
---

```dart
typedef MenuAcceleratorChildBuilder =
    Widget Function(BuildContext context, String label, int index)
```

用于构建 [MenuAcceleratorLabel] 的 [MenuAcceleratorLabel.builder] 函数所使用的构建器函数类型。

{@template material_ui.menu_anchor.menu_accelerator_child_builder.args}
该函数的参数如下：

- `context` 提供要使用的 [BuildContext]。
- `label` 是相关 [MenuAcceleratorLabel] 的 [MenuAcceleratorLabel.label] 属性，已去除加速键标记。
- `index` 是与此加速键对应的字符在 `label.characters` 中的索引。如果为 -1，则不应高亮该加速键。否则，渲染标签时应以某种方式高亮该字符（通常加下划线）。需要注意的是，`index` 并不是 [String] 类型 `label` 中的索引，而是 `label.characters` 返回的 [Characters] 可迭代对象中的索引，因此它以用户可见字符（即字素簇）为单位，而非 Unicode 码点。
  {@endtemplate}

另请参阅：

- [MenuAcceleratorLabel.defaultLabelBuilder]，作为 [MenuAcceleratorLabel.builder] 默认值的实现。
