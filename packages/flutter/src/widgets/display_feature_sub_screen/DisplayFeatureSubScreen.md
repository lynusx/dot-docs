---
title: DisplayFeatureSubScreen
slug: DisplayFeatureSubScreen-class
---

对 [child] 进行定位，使其避免与任何将屏幕分割为多个子屏幕的 [DisplayFeature] 重叠。

当以下两个条件都满足时，[DisplayFeature] 会将屏幕分割为多个子屏幕：

- 它遮挡了屏幕，即它所占据的面积不为 0，或者其 `state` 为 [DisplayFeatureState.postureHalfOpened]。
- 它的高度至少与屏幕相同，从而产生左右两个子屏幕；或者它的宽度至少与屏幕相同，从而产生上下两个子屏幕。

确定各个子屏幕后，会使用距 [anchorPoint] 最近的那个子屏幕来渲染内容。

如果没有提供 [anchorPoint]，则会使用 [Directionality]：

- 对于 [TextDirection.ltr]，[anchorPoint] 为 `Offset.zero`，这会使内容出现在左上方的子屏幕中。
- 对于 [TextDirection.rtl]，[anchorPoint] 为 `Offset(double.maxFinite, 0)`，这会使内容出现在右上方的子屏幕中。

如果没有提供 [anchorPoint]，且树中没有 [Directionality] 祖先组件，则该组件会在调试模式下构建时触发断言。

与 [SafeArea] 类似，此组件假设它与最近的 [MediaQuery] 祖先之间没有额外的 padding。[child] 会被包裹在一个新的 [MediaQuery] 实例中，该实例包含所选子屏幕中存在的各个 [DisplayFeature]，坐标相对于该子屏幕。padding 也会被相应调整，将此组件所避开的各边清零。

另请参阅：

- [showDialog]，一种显示 [DialogRoute] 的方式。
- [showCupertinoDialog]，用于显示 iOS 风格的对话框。

## 构造函数

### new

```dart
const DisplayFeatureSubScreen({
  Key? key,
  Offset? anchorPoint,
  required Widget child,
})
```

创建一个对其子组件进行定位、使其避开各个 display feature 的组件。

## 静态方法

### avoidBounds

```dart
Iterable<Rect> avoidBounds(MediaQueryData mediaQuery)
```

返回屏幕上被 display feature 遮挡的区域。

当 [DisplayFeature] 所占据的面积不为 0，或者其 `state` 为 [DisplayFeatureState.postureHalfOpened] 时，它会遮挡屏幕。

### subScreensInBounds

```dart
Iterable<Rect> subScreensInBounds(
  Rect wantedBounds,
  Iterable<Rect> avoidBounds,
)
```

返回将 [wantedBounds] 沿着 [avoidBounds] 中至少同样高或同样宽的各项分割后得到的子屏幕。

## 实例属性

### anchorPoint

{@template flutter.widgets.DisplayFeatureSubScreen.anchorPoint}
用于挑选最近子屏幕的锚点。

如果该锚点位于某个子屏幕内部，则会挑选该子屏幕；否则，会使用边缘距该点最近的子屏幕。

[Offset.zero] 是可用屏幕空间的左上角。对于垂直分割的双屏设备，这是左侧屏幕的左上角。

为 null 时，会使用 [Directionality]：

- 对于 [TextDirection.ltr]，[anchorPoint] 为 [Offset.zero]，这会使左上方的子屏幕被挑选。
- 对于 [TextDirection.rtl]，[anchorPoint] 为 `Offset(double.maxFinite, 0)`，这会使右上方的子屏幕被挑选。
  {@endtemplate}

### child

树中位于该组件之下的组件。

[child] 上 [MediaQuery] 的 padding 会被相应调整，将此组件所避开的各边清零。[child] 的 [MediaQuery] 将不再包含任何将屏幕分割为子屏幕的 display feature。

{@macro flutter.widgets.ProxyWidget.child}
