---
title: SliverSafeArea
slug: SliverSafeArea-class
---

一个通过施加足够内边距来使另一个 sliver 避开操作系统侵入区域的 sliver。

例如，它会让 sliver 缩进足够的距离，以避开屏幕顶部的状态栏。

它同样会让 sliver 缩进足够的距离，以避开 iPhone X 的“刘海”（The Notch），或显示屏其他类似的特殊物理特征。

如果指定了 [minimum] 内边距，将应用该最小内边距与安全区域内边距二者中较大的一个。

另请参阅：

- [SafeArea]，用于让盒状组件避开操作系统侵入区域。
- [SliverPadding]，用于对 sliver 施加一般性的内边距。
- [MediaQuery]，窗口内边距即从中获取。
- [dart:ui.FlutterView.padding]，用于报告来自操作系统的内边距。

## 构造函数

### new

```dart
const SliverSafeArea({
  Key? key,
  bool left = true,
  bool top = true,
  bool right = true,
  bool bottom = true,
  EdgeInsets minimum = EdgeInsets.zero,
  required Widget sliver,
})
```

创建一个避开操作系统界面元素的 sliver。

## 实例属性

### bottom

是否避开屏幕底部的系统侵入区域。

### left

是否避开左侧的系统侵入区域。

### minimum

要施加的最小内边距。

将应用最小内边距与媒体内边距二者中较大的一个。

### right

是否避开右侧的系统侵入区域。

### sliver

树中位于该 sliver 下方的 sliver。

传递给 [sliver] 的 [MediaQuery] 内边距会相应调整，将该 sliver 已避开的那些边归零。

### top

是否避开屏幕顶部的系统侵入区域，通常指系统状态栏。
