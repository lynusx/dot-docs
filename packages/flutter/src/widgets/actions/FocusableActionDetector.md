---
title: FocusableActionDetector
slug: FocusableActionDetector-class
---

一个组件，把 [Actions]、[Shortcuts]、[MouseRegion] 和 [Focus] 组件的功能结合起来，创建一个可定义动作和按键绑定、并为处理焦点和悬停高亮提供回调的检测器。

{@youtube 560 315 https://www.youtube.com/watch?v=R84AGg0lKs8}

此组件可用于为控件赋予所需的焦点和悬停检测模式。它最常用于编写新的控件组件，且该新控件需要支持键盘遍历和激活。

{@tool dartpad}
本示例展示了如何为一个自定义控件添加键盘交互：该控件在被悬停和获得焦点时会改变颜色，并可以通过触摸激活或在"And Me"按钮获得键盘焦点时按下键盘上的 `X` 键来激活，从而切换一盏灯的开关（尝试之前请先用 TAB 键把焦点移动到"And Me"按钮上）。

本示例为 `X` 键定义了自己的按键绑定，但在这种情况下，[WidgetsApp]（[MaterialApp] 和 [CupertinoApp] 的父级）创建的默认按键绑定中，也存在一个针对 [ActivateAction] 的默认按键绑定，因此按 `ENTER` 键同样能激活这些按钮。

** See code in examples/api/lib/widgets/actions/focusable_action_detector.0.dart **
{@end-tool}

此组件没有任何视觉呈现，只是一个提供焦点和悬停能力的检测器。

它会承载自己的 [FocusNode]，如果提供了 [focusNode]，则使用给定的那个。

## 构造函数

### new

```dart
const FocusableActionDetector({
  Key? key,
  bool enabled = true,
  FocusNode? focusNode,
  bool autofocus = false,
  bool descendantsAreFocusable = true,
  bool descendantsAreTraversable = true,
  Map<ShortcutActivator, Intent>? shortcuts,
  Map<Type, Action<Intent>>? actions,
  ValueChanged<bool>? onShowFocusHighlight,
  ValueChanged<bool>? onShowHoverHighlight,
  ValueChanged<bool>? onFocusChange,
  MouseCursor mouseCursor = MouseCursor.defer,
  bool includeFocusSemantics = true,
  required Widget child,
})
```

创建一个 const 的 [FocusableActionDetector]。

## 实例属性

### actions

{@macro flutter.widgets.actions.actions}

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### child

此 [FocusableActionDetector] 组件的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### descendantsAreFocusable

{@macro flutter.widgets.Focus.descendantsAreFocusable}

### descendantsAreTraversable

{@macro flutter.widgets.Focus.descendantsAreTraversable}

### enabled

此组件是否启用。

如果禁用，将不会发送更新高亮或焦点状态所需的任何通知，也不会定义或响应任何动作或快捷键。

禁用时，仍会向组件树中添加 [Focus]，但会把 [Focus.canRequestFocus] 设为 false。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### includeFocusSemantics

是否包含来自 [Focus] 的语义信息。

默认为 true。

### mouseCursor

鼠标指针进入或悬停在此组件上时使用的光标样式。

[mouseCursor] 默认为 [MouseCursor.defer]，即把光标的选择权交给命中测试顺序中排在其后的下一个区域。

### onFocusChange

焦点发生变化时会被调用的函数。

如果 [focusNode] 拥有主焦点，会以 true 作为参数调用。

### onShowFocusHighlight

需要显示或隐藏焦点高亮时会被调用的函数。

组件卸载时不会触发此方法。

### onShowHoverHighlight

需要显示或隐藏悬停高亮时会被调用的函数。

组件卸载时不会触发此方法。

### shortcuts

{@macro flutter.widgets.shortcuts.shortcuts}
