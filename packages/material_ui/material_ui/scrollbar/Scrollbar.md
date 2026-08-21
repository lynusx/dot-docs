---
title: Scrollbar
slug: Scrollbar-class
---

一个 Material Design 滚动条。

要为 [ScrollView] 添加滚动条，请将该滚动视图组件包裹在 [Scrollbar] 组件中。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=DbkIQSvwnZc) 上了解更多关于 [Scrollbar] 的信息。

有关更多信息，请参阅 [RawScrollbar]。

在 iOS 平台上，默认会动态切换为 [CupertinoScrollbar]，即 iOS 风格的滚动条。

当处于 [WidgetState.dragged] 状态，或在桌面和 Web 平台上处于 [WidgetState.hovered] 状态时，滚动条滑块（thumb）的颜色会发生变化。可以使用 [ScrollbarThemeData.thumbColor] 更改这些与状态相关的颜色选择。

<callout-box>

此示例展示了一个在滚动发生时执行淡入淡出动画的 [Scrollbar]。当用户滚动时，滚动条会淡入显示；当滚动停止时，会淡出消失。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scrollbar/scrollbar.0.dart#body}

</callout-box>

<callout-box>

当 [thumbVisibility] 为 true 时，滚动条滑块将始终保持可见，不带淡入淡出动画。这要求向 controller 提供一个 [ScrollController]，或者存在可用的 [PrimaryScrollController]。

当 [ScrollView.scrollDirection] 为 [Axis.horizontal] 时，建议让 [Scrollbar] 始终可见，因为水平方向的滚动不容易被用户发现。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scrollbar/scrollbar.1.dart#body}

</callout-box>

可以使用 [trackVisibility] 添加滚动条轨道（track）。也可以在悬停事件触发时绘制轨道，或通过 [ScrollbarThemeData.trackVisibility] 基于任意 [WidgetState] 绘制。

可以使用 [ScrollbarThemeData.thickness]，让轨道和滚动条滑块的 [thickness] 根据 [WidgetState] 动态变化。

另请参阅：

- [RawScrollbar]，一种带有淡入淡出效果的基础滚动条，此类对其进行扩展，添加了更多动画和行为。
- [ScrollbarTheme]，用于配置 Scrollbar 的外观。
- [CupertinoScrollbar]，iOS 风格的滚动条。
- [ListView]，显示一个线性、可滚动的子组件列表。
- [GridView]，显示一个二维、可滚动的子组件数组。

## 构造函数

### new

```dart
const Scrollbar({
  super.key,
  required Widget child,
  ScrollController? controller,
  bool? thumbVisibility,
  bool? trackVisibility,
  double? thickness,
  Radius? radius,
  ScrollNotificationPredicate? notificationPredicate,
  bool? interactive,
  ScrollbarOrientation? scrollbarOrientation,
})
```

创建一个 Material Design 滚动条，默认会连接到 [child] 最近的 Scrollable 后代。

[child] 应该是 [ScrollNotification] 通知的来源，通常是一个 [Scrollable] 组件。

如果 [controller] 为 null，默认行为是使用 [PrimaryScrollController] 启用滚动条拖动。

当为 null 时，[thickness] 在桌面和 Web 平台上默认为 8.0 像素，在移动平台上默认为 4.0 像素。[radius] 为 null 时，滚动条滑块的圆角默认使用 8.0 像素的圆形半径，但在 [TargetPlatform.android] 上运行时例外，此时滑块渲染时不带圆角。

## 实例属性

### child

{@macro flutter.widgets.Scrollbar.child}

### controller

用于实现 Scrollbar 拖动的 [ScrollController]。

有关更多信息，请参阅 [RawScrollbar.controller]。

### interactive

{@macro flutter.widgets.Scrollbar.interactive}

### notificationPredicate

{@macro flutter.widgets.Scrollbar.notificationPredicate}

### radius

滚动条滑块圆角矩形边角的 [Radius]。

如果为 null，默认值取决于具体平台。在 [TargetPlatform.android] 上，滚动条滑块不应用圆角。在 [TargetPlatform.iOS] 上，使用 [CupertinoScrollbar.defaultRadius]。其余平台的默认 [Radius.circular] 为 8.0 像素。

### scrollbarOrientation

{@macro flutter.widgets.Scrollbar.scrollbarOrientation}

### thickness

滚动条在可滚动组件交叉轴方向上的厚度。

如果为 null，默认值取决于具体平台。在 [TargetPlatform.android] 上，默认厚度为 4.0 像素。在 [TargetPlatform.iOS] 上，使用 [CupertinoScrollbar.defaultThickness]。其余平台的默认厚度为 8.0 像素。

### thumbVisibility

指示即使当前没有正在进行的滚动，滚动条滑块也应保持可见。

有关更多信息，请参阅 [RawScrollbar.thumbVisibility]。

如果此属性为 null，将使用 [ThemeData.scrollbarTheme] 的 [ScrollbarThemeData.thumbVisibility]。如果该值也为 null，则默认值为 false。

如果滑块可见性与滚动条的 Material 状态相关，请使用全局的 [ScrollbarThemeData.thumbVisibility]，或覆盖子树的主题数据。

### trackVisibility

{@macro flutter.widgets.Scrollbar.trackVisibility}

如果此属性为 null，将使用 [ThemeData.scrollbarTheme] 的 [ScrollbarThemeData.trackVisibility]。如果该值也为 null，则默认值为 false。

如果轨道可见性与滚动条的 Material 状态相关，请使用全局的 [ScrollbarThemeData.trackVisibility]，或覆盖子树的主题数据。
