---
title: SafeArea
slug: SafeArea-class
---

一个通过施加足够内边距（padding）来使其子组件避开操作系统侵入区域的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=lkF0TQJO0bA}

如果指定了 [minimum] 内边距，将应用该最小内边距与安全区域内边距二者中较大的一个。

{@tool dartpad}
此示例展示了 `SafeArea` 如何在移动设备屏幕内应用内边距，以使相关内容完全可见。

** See code in examples/api/lib/widgets/safe_area/safe_area.0.dart **
{@end-tool}

{@tool snippet}

此示例创建了一个包含文本的蓝色方框，该方框已施加足够的内边距，以避开操作系统的侵入区域。

```dart
SafeArea(
  child: Container(
    constraints: const BoxConstraints.expand(),
    alignment: Alignment.center,
    color: Colors.blue,
    child: const Text('Hello, World!'),
  ),
)
```

{@end-tool}

### [MediaQuery] 的影响

传递给 [child] 的 [MediaQuery] 内边距会相应调整，将该组件已避开的那些边归零。

{@youtube 560 315 https://www.youtube.com/watch?v=ceCo8U0XHqw}

另请参阅：

- [SliverSafeArea]，用于让 sliver 避开操作系统侵入区域。
- [Padding]，用于对组件施加一般性的内边距。
- [MediaQuery]，视图内边距即从中获取。
- [dart:ui.FlutterView.padding]，用于报告来自操作系统的内边距。

## 构造函数

### new

```dart
const SafeArea({
  Key? key,
  bool left = true,
  bool top = true,
  bool right = true,
  bool bottom = true,
  EdgeInsets minimum = EdgeInsets.zero,
  bool maintainBottomViewPadding = false,
  required Widget child,
})
```

创建一个避开操作系统界面元素的组件。

## 实例属性

### bottom

是否避开屏幕底部的系统侵入区域。

### child

树中位于该组件下方的组件。

传递给 [child] 的 [MediaQuery] 内边距会相应调整，将该组件已避开的那些边归零。

{@macro flutter.widgets.ProxyWidget.child}

### left

是否避开左侧的系统侵入区域。

### maintainBottomViewPadding

指定 [SafeArea] 是否应保持底部的 [MediaQueryData.viewPadding]，而不是底部的 [MediaQueryData.padding]，默认为 false。

例如，如果 SafeArea 上方显示了一个屏幕键盘，可以在该遮挡物下方保持内边距，而不是将其消耗掉。当布局中包含灵活组件时，这一点会很有帮助——因为内边距值的变化，这些组件在打开软键盘时可能会发生可见的位移。将此项设为 true 可以避免这种界面偏移。

### minimum

要施加的最小内边距。

将应用最小内边距与媒体内边距二者中较大的一个。

### right

是否避开右侧的系统侵入区域。

### top

是否避开屏幕顶部的系统侵入区域，通常指系统状态栏。
