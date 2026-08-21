---
title: MaterialScrollBehavior
slug: MaterialScrollBehavior-class
---

描述 [MaterialApp] 中 [Scrollable] 组件的行为。

{@macro flutter.widgets.scrollBehavior}

设置 [MaterialScrollBehavior] 后，在 [TargetPlatform.android] 和 [TargetPlatform.fuchsia] 平台上运行时，会为 [Scrollable] 的后代应用 [GlowingOverscrollIndicator]。

在桌面平台上，如果 [Scrollable] 组件沿 [Axis.vertical] 滚动，则会应用 [Scrollbar]。

如果滚动方向为 [Axis.horizontal]，滚动视图的可发现性较低，因此在这种情况下，建议直接或通过 [buildScrollbar] 方法添加滚动条。

[ThemeData.useMaterial3] 指定了 [TargetPlatform.android] 上使用的越界滚动指示器，默认值为 true，此时会使用 [StretchingOverscrollIndicator]。将 [ThemeData.useMaterial3] 设为 false 则会改用 [GlowingOverscrollIndicator]。

另请参阅：

- [ScrollBehavior]，此类扩展自的默认滚动行为。

## 构造函数

### new

```dart
const MaterialScrollBehavior()
```

创建一个 MaterialScrollBehavior，它会根据当前平台和提供的 [ScrollableDetails]，为 [Scrollable] 装饰 [StretchingOverscrollIndicator] 和 [Scrollbar]。

[ThemeData.useMaterial3] 指定了 [TargetPlatform.android] 上使用的越界滚动指示器，默认值为 true，此时会使用 [StretchingOverscrollIndicator]。将 [ThemeData.useMaterial3] 设为 false 则会改用 [GlowingOverscrollIndicator]。
