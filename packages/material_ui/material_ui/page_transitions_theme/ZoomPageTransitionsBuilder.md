---
title: ZoomPageTransitionsBuilder
slug: ZoomPageTransitionsBuilder-class
---

[PageTransitionsTheme] 用它定义一种缩放式的 [MaterialPageRoute] 页面过渡动画，效果类似 Android Q 上使用的默认页面过渡。

另请参阅：

- [FadeUpwardsPageTransitionsBuilder]，定义了一种类似 Android O 提供的页面过渡效果。
- [OpenUpwardsPageTransitionsBuilder]，定义了一种类似 Android P 提供的页面过渡效果。
- [CupertinoPageTransitionsBuilder]，定义了一种与原生 iOS 页面过渡效果一致的水平页面过渡。
- [PredictiveBackPageTransitionsBuilder]，定义了一种页面过渡效果，允许在 Android 上预览当前路由背后的内容。
- [FadeForwardsPageTransitionsBuilder]，定义了一种类似 Android U 提供的页面过渡效果。

## 构造函数

### new

```dart
const ZoomPageTransitionsBuilder({
  bool allowSnapshotting = true,
  bool allowEnterRouteSnapshotting = true,
  Color? backgroundColor,
})
```

构造一个与 Android Q 上使用的过渡效果相匹配的页面过渡动画。

## 实例属性

### allowEnterRouteSnapshotting

在过渡动画期间，是否对进入的路由启用快照功能。

如果未指定，默认为 true。如果为 false，则不会对正在过渡进入的路由应用路由快照，例如从路由 A 过渡到路由 B 时，B 不会被生成快照。

### allowSnapshotting

缩放式页面过渡是否倾向于对进入和退出的路由的快照进行动画处理。

如果未指定，默认为 true。

当此值为 true 时，缩放式页面过渡会对进入和退出的路由生成快照，然后对这些快照（而不是底层组件本身）进行动画处理，以提升过渡效果的性能。

这通常意味着，在路由过渡动画播放期间，进入/退出路由上发生的动画可能会显得静止不动——除非它们是 Hero 动画，或是绘制在单独叠加层中的内容。

<callout-box>

此示例展示了一个在 Android 上禁用缩放过渡快照功能的 [MaterialApp]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/page_transitions_theme/page_transitions_theme.1.dart#body}

</callout-box>

另请参阅：

- [PageRoute.allowSnapshotting]，可按路由单独启用或禁用快照功能。

### backgroundColor

过渡期间淡入淡出的幕布（背景）颜色。

如果未提供，则默认为当前主题的 [ColorScheme.surface] 颜色。
