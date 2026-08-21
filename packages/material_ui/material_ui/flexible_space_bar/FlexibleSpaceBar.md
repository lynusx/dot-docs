---
title: FlexibleSpaceBar
slug: FlexibleSpaceBar-class
---

Material Design [AppBar] 中可以展开、折叠和拉伸的部分。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=mSc7qFzxHDw) 上了解更多关于 [FlexibleSpaceBar] 的信息。

灵活空间栏最常用于 [SliverAppBar.flexibleSpace] 字段，它会随着应用滚动而展开和收缩，使 [AppBar] 从应用顶部延伸到应用可滚动内容的顶部。使用 [SliverAppBar.flexibleSpace] 时，[SliverAppBar.expandedHeight] 必须足够大，以容纳 [SliverAppBar.flexibleSpace] 组件。

此外还包含拉伸行为的相关功能。当 [SliverAppBar.stretch] 为 true，且 [ScrollPhysics] 允许过度滚动时，该空间会随着过度滚动而拉伸。

用于设置 [AppBar] 尺寸的组件必须使用 [FlexibleSpaceBar.createSettings] 返回的组件将其包裹起来，以便将尺寸信息传递给 [FlexibleSpaceBar]。

<callout-box>

此示例应用演示了在 [SliverAppBar] 中使用 [FlexibleSpaceBar] 时的各种特性。该应用栏配置为可拉伸进入过度滚动区域，并使用 [FlexibleSpaceBar.stretchModes] 应用了 `fadeTitle`、`blurBackground` 和 `zoomBackground` 效果。该应用栏还默认使用了 [CollapseMode.parallax]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/flexible_space_bar/flexible_space_bar.0.dart#body}

</callout-box>

另请参阅：

- [SliverAppBar]，实现了展开和收缩效果。
- [AppBar]，被 [SliverAppBar] 使用。
- <https://material.io/design/components/app-bars-top.html#behavior>

## 构造函数

### new

```dart
const FlexibleSpaceBar({
  super.key,
  Widget? title,
  Widget? background,
  bool? centerTitle,
  EdgeInsetsGeometry? titlePadding,
  CollapseMode collapseMode = CollapseMode.parallax,
  List<StretchMode> stretchModes = const <StretchMode>[
    StretchMode.zoomBackground,
  ],
  double expandedTitleScale = 1.5,
})
```

创建一个灵活空间栏。

最常用于 [AppBar.flexibleSpace] 字段。

## 静态方法

### createSettings

```dart
Widget createSettings({
  double? toolbarOpacity,
  double? minExtent,
  double? maxExtent,
  bool? isScrolledUnder,
  bool? hasLeading,
  required double currentExtent,
  required Widget child,
})
```

包裹一个包含 [AppBar] 的组件，以便将尺寸信息传递给 [FlexibleSpaceBar]。

由 [Scaffold] 和 [SliverAppBar] 使用。

`toolbarOpacity` 影响工具栏内文本的透明程度。`minExtent` 设置结果 [FlexibleSpaceBar] 完全折叠时的最小高度。`maxExtent` 设置结果 [FlexibleSpaceBar] 完全展开时的最大高度。`currentExtent` 用于在初始化时设置 [FlexibleSpaceBar] 中 [FlexibleSpaceBar.background] 和 [FlexibleSpaceBar.title] 组件的缩放比例。如果 [FlexibleSpaceBar] 与应用的主可滚动区域重叠，则 `scrolledUnder` 为 true；如果不重叠，则为 false；如果调用方尚未确定，则为 null。另请参阅：

- [FlexibleSpaceBarSettings]，创建一个设置对象，可用于向 [FlexibleSpaceBar] 指定这些设置。

## 实例属性

### background

展开时显示在 [title] 后方。

通常是一个将 [Image.fit] 设置为 [BoxFit.cover] 的 [Image] 组件。

### centerTitle

标题是否应当居中显示。

如果标题的长度超过可用空间，请将此属性设置为 false。这会使标题对齐到灵活空间栏的起始位置，并对标题应用 [titlePadding]。

默认情况下，当前目标平台为 [TargetPlatform.iOS] 或 [TargetPlatform.macOS] 时此属性为 true，否则为 false。

### collapseMode

滚动时的折叠效果。

默认为 [CollapseMode.parallax]。

### expandedTitleScale

定义当用户向下滚动导致 FlexibleSpaceBar 展开时，标题的缩放程度。标题会在保持其左下角位置（如果 [centerTitle] 为 true，则为底部居中位置）不变的同时，沿 x 轴和 y 轴均匀缩放。

默认值为 1.5，且必须大于 1。

### stretchModes

过度滚动时的拉伸效果。

默认包含 [StretchMode.zoomBackground]。

### title

灵活空间栏展开时的主要内容。

通常是一个 [Text] 组件。

### titlePadding

定义 [title] 相对于组件左下角或居中位置的内缩距离。

通常此属性用于调整标题相对于左下角的内缩距离，并与 [centerTitle] 为 false 的设置搭配使用。

如果 [centerTitle] 为 true，则标题会在灵活空间栏内居中显示，底部内边距为 16.0 像素。

如果 [centerTitle] 为 false 且 [FlexibleSpaceBarSettings.hasLeading] 为 true，则标题会对齐到灵活空间栏的起始位置，并应用 [titlePadding]。如果 [titlePadding] 为空，则默认起始内边距为 72.0 像素，底部内边距为 16.0 像素。
