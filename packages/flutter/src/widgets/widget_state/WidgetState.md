---
title: WidgetState
slug: WidgetState-enum
---

部分组件在接收用户输入时可能进入的交互状态。

这些状态由 https://m3.material.io/foundations/interaction/states 定义，但不限于 Material 设计体系或库。

部分组件使用 `Set<WidgetState>` 来跟踪其当前状态。

另请参阅：

- [MaterialState]，`WidgetState` 的 Material 专用版本。
- [WidgetStateProperty]，用于表示能够根据组件状态"解析"出不同值的对象的接口。
  {@template flutter.widgets.WidgetStateProperty.implementations}
- [WidgetStateColor]，一个实现了 `WidgetStateProperty` 的 [Color]，用于需要接受 [Color] 或 `WidgetStateProperty<Color>` 的 API 中。
- [WidgetStateMouseCursor]，一个实现了 `WidgetStateProperty` 的 [MouseCursor]，用于需要接受 [MouseCursor] 或 [WidgetStateProperty<MouseCursor>] 的 API 中。
- [WidgetStateOutlinedBorder]，一个实现了 `WidgetStateProperty` 的 [OutlinedBorder]，用于需要接受 [OutlinedBorder] 或 [WidgetStateProperty<OutlinedBorder>] 的 API 中。
- [WidgetStateBorderSide]，一个实现了 `WidgetStateProperty` 的 [BorderSide]，用于需要接受 [BorderSide] 或 [WidgetStateProperty<BorderSide>] 的 API 中。
- [WidgetStateTextStyle]，一个实现了 `WidgetStateProperty` 的 [TextStyle]，用于需要接受 [TextStyle] 或 [WidgetStateProperty<TextStyle>] 的 API 中。
  {@endtemplate}

## 枚举值

### hovered

用户将鼠标指针拖动到给定组件上时的状态。

参见：https://material.io/design/interaction/states.html#hover。

### focused

用户通过键盘导航到给定组件时的状态。

有时点按组件也会触发该状态。例如，点按 [TextField] 后它会变为 [focused] 状态。

参见：https://material.io/design/interaction/states.html#focus。

### pressed

用户正在主动按压给定组件时的状态。

参见：https://material.io/design/interaction/states.html#pressed。

### dragged

用户将该组件从一处拖动到另一处时的状态。

https://material.io/design/interaction/states.html#dragged。

### selected

该项已被选中时的状态。

适用于可切换的元素（如 chip 和复选框），以及从一组选项中选出的元素（如标签页和单选按钮）。

参见：https://material.io/design/interaction/states.html#selected。

### scrolledUnder

该组件与下方可滚动内容发生重叠时的状态。

[AppBar] 使用此状态来表示主可滚动内容已向上滚动并处于应用栏之下。

### disabled

该组件被禁用、无法交互时的状态。

禁用的组件不应响应悬停、聚焦、按压或拖动交互。

参见：https://material.io/design/interaction/states.html#disabled。

### error

该组件进入某种无效状态时的状态。

参见 https://material.io/design/interaction/states.html#usage。
