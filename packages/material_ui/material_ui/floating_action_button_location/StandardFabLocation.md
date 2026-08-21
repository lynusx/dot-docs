---
title: StandardFabLocation
slug: StandardFabLocation-class
---

一个基类，用于简化配合 [FabTopOffsetY]、[FabFloatOffsetY]、[FabDockedOffsetY]、[FabStartOffsetX]、[FabCenterOffsetX]、[FabEndOffsetX] 和 [FabMiniOffsetAdjustment] 等 Mixin 构建 [FloatingActionButtonLocation] 的过程。

[FloatingActionButtonLocation] 的一个子类，它通过另外三个方法实现自身的 [getOffset] 方法：[getOffsetX]、[getOffsetY] 和 [isMini]。

该类上不同的 Mixin 会重写不同的方法，因此组合一组 Mixin 即可创建出一个浮动操作按钮位置。

例如：位置 [FloatingActionButtonLocation.miniEndTop] 基于一个继承自 [StandardFabLocation] 的类，该类混入了 [FabMiniOffsetAdjustment]、[FabEndOffsetX] 和 [FabTopOffsetY]。

你可以创建自己的 [StandardFabLocation] 子类来实现自定义的 [FloatingActionButtonLocation]。

<callout-box>

这是一个用户自定义 [FloatingActionButtonLocation] 的示例。

该示例展示了一个带有 [AppBar]、[BottomAppBar] 的 [Scaffold]，以及一个使用自定义 [FloatingActionButtonLocation] 的 [FloatingActionButton]。

这个新的 [FloatingActionButtonLocation] 通过继承 [StandardFabLocation] 并混入 [FabEndOffsetX] 和 [FabFloatOffsetY] 两个 Mixin 来定义，并重写了 [getOffsetX] 方法以调整 FAB 的 x 坐标，从而创建出一个与 [FloatingActionButtonLocation.endFloat] 略有不同的 [FloatingActionButtonLocation]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/floating_action_button_location/standard_fab_location.0.dart#body}

</callout-box>

## 构造函数

### new

```dart
const StandardFabLocation()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可用于 const 表达式。

## 实例方法

### getOffsetX

```dart
double getOffsetX(
  ScaffoldPrelayoutGeometry scaffoldGeometry,
  double adjustment,
)
```

根据 [Scaffold] 的布局，获取放置 [FloatingActionButton] 所需的 x 轴偏移量。

由 [getOffset] 用于计算其 x 坐标。

### getOffsetY

```dart
double getOffsetY(
  ScaffoldPrelayoutGeometry scaffoldGeometry,
  double adjustment,
)
```

根据 [Scaffold] 的布局，获取放置 [FloatingActionButton] 所需的 y 轴偏移量。

由 [getOffset] 用于计算其 y 坐标。

### isMini

```dart
bool isMini()
```

一个函数，返回此 [StandardFabLocation] 是否针对迷你 [FloatingActionButton] 做了优化。
