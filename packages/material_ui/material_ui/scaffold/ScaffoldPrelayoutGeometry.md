---
title: ScaffoldPrelayoutGeometry
slug: ScaffoldPrelayoutGeometry-class
---

除 [FloatingActionButton] 外，[Scaffold] 所有内容布局完成后的几何信息。

[Scaffold] 会将这份预布局几何信息传递给其 [FloatingActionButtonLocation]，后者会生成一个 [Offset]，[Scaffold] 用它来定位 [FloatingActionButton]。

有关 [Scaffold] 完成布局后的几何信息说明，请参阅 [ScaffoldGeometry]。

## 构造函数

### new

```dart
const ScaffoldPrelayoutGeometry({
  required Size bottomSheetSize,
  required double contentBottom,
  required double contentTop,
  required Size floatingActionButtonSize,
  required EdgeInsets minInsets,
  required EdgeInsets minViewPadding,
  required Size scaffoldSize,
  required Size snackBarSize,
  required Size materialBannerSize,
  required TextDirection textDirection,
})
```

抽象 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 实例属性

### bottomSheetSize

[Scaffold] 的 [BottomSheet] 的 [Size]。

如果 [Scaffold] 当前没有显示 [BottomSheet]，此值将为 [Size.zero]。

### contentBottom

从 Scaffold 的原点到 [Scaffold.body] 底部的垂直距离。

这在用于将 [FloatingActionButton] 放置在屏幕底部、同时使其保持在 [BottomSheet]、[Scaffold.bottomNavigationBar] 或键盘上方的 [FloatingActionButtonLocation] 中很有用。

[Scaffold.body] 的布局已经考虑了 [minInsets]。这意味着 [FloatingActionButtonLocation] 在将 [FloatingActionButton] 与 [contentBottom] 对齐时，无需再考虑 [minInsets] 的 [EdgeInsets.bottom]。

### contentTop

从 [Scaffold] 的原点到 [Scaffold.body] 顶部的垂直距离。

这在用于将 [FloatingActionButton] 放置在屏幕顶部、同时使其保持在 [Scaffold.appBar] 下方的 [FloatingActionButtonLocation] 中很有用。

[Scaffold.body] 的布局已经考虑了 [minInsets]。这意味着 [FloatingActionButtonLocation] 在将 [FloatingActionButton] 与 [contentTop] 对齐时，无需再考虑 [minInsets] 的 [EdgeInsets.top]。

### floatingActionButtonSize

[Scaffold.floatingActionButton] 的 [Size]。

如果 [Scaffold.floatingActionButton] 为 null，此值将为 [Size.zero]。

### materialBannerSize

[Scaffold] 的 [MaterialBanner] 的 [Size]。

如果 [Scaffold] 没有显示 [MaterialBanner]，此值将为 [Size.zero]。

### minInsets

为使 [FloatingActionButton] 保持可见而需要施加的最小内边距。

此值是在 [Scaffold] 的 [BuildContext] 中调用 [MediaQueryData.padding] 的结果，可用于为 [FloatingActionButton] 添加内边距，以避开系统状态栏或键盘之类的特性。

如果 [Scaffold.resizeToAvoidBottomInset] 设置为 false，[minInsets] 的 [EdgeInsets.bottom] 将为 0.0。

### minViewPadding

为使交互元素处于安全、不受遮挡的空间内所需的最小内边距。

当 [Scaffold.resizeToAvoidBottomInset] 为 false，或 [MediaQueryData.viewInsets] 大于 0.0 时，此值反映 [Scaffold] 的 [BuildContext] 的 [MediaQueryData.viewPadding]。这有助于区分屏幕上不同类型的遮挡物，例如软件键盘和设备物理刘海。

### scaffoldSize

整个 [Scaffold] 的 [Size]。

如果 [Scaffold] 内容的 [Size] 因诸如 [Scaffold.resizeToAvoidBottomInset] 或键盘弹出等取值而改变，[scaffoldSize] 不会反映这些变化。

这意味着，若 [FloatingActionButtonLocation] 设计为根据键盘弹出等事件重新定位 [FloatingActionButton]，应使用 [minInsets] 以确保 [FloatingActionButton] 有足够的内边距以保持可见。

有关应施加的合适内边距的更多信息，请参阅 [minInsets] 和 [MediaQueryData.padding]。

### snackBarSize

[Scaffold] 的 [SnackBar] 的 [Size]。

如果 [Scaffold] 没有显示 [SnackBar]，此值将为 [Size.zero]。

### textDirection

[Scaffold] 的 [BuildContext] 的 [TextDirection]。
