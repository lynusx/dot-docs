---
title: ToggleableStateMixin
slug: ToggleableStateMixin-mixin
---

一个用于实现带切换动画的可切换（toggleable）控件的 [StatefulWidget] mixin（例如 [Switch]、[CupertinoSwitch]、[Checkbox]、[CupertinoCheckbox]、[Radio] 和 [CupertinoRadio]）。

该 mixin 实现了切换控件的逻辑（例如点击时），并提供一系列动画控制器，用于让控件从一个状态过渡到另一个状态。它对可切换组件的视觉表现不做任何规定，视觉效果由传给 [buildToggleable] 的 [CustomPainter] 定义。使用此 mixin 的 [State] 对象应在其 [build] 方法中调用该方法。

## 实例属性

### downPosition

无 setter
指针触碰 Toggleable 时最近一次的 [Offset] 位置。

如果当前没有指针触碰 Toggleable，或 [isInteractive] 为 false，则为 null。

### isInteractive

无 setter
该控件的 [value] 是否可以通过用户交互改变。

如果 [onChanged] 回调非空，则该控件被视为可交互；如果回调为 null，则该控件被禁用、不可交互。例如，被禁用的复选框会以灰色显示，且其值无法更改。

### onChanged

无 setter
控件值发生变化时调用。

如果点击了该控件，[onChanged] 会立即以新的值被调用。

如果该回调非空，则该控件被视为可交互（参见 [isInteractive]）；如果回调为 null，则该控件被禁用、不可交互。例如，被禁用的复选框会以灰色显示，且其值无法更改。

### position

无 setter
该控件的视觉值。

当控件处于未激活状态时，[value] 为 false，该动画的值为 0.0。当控件处于激活状态时，value 为 true，或者 tristate 为 true 且 value 为 null；此时该动画的值为 1.0。当控件从未激活变为激活（或反之）时，[value] 是目标值，该动画会从 0.0 逐渐更新到 1.0（或反之）。

### positionController

无 setter
供子类用于操控该控件的视觉值。

某些控件会通过更新其视觉值来响应用户输入。例如，拖动开关时，滑块会从一个位置移动到另一个位置。这些控件通过操控此动画控制器来更新它们的 [position]，并在动画到达 0.0 或 1.0 时最终触发 [onChanged] 回调。

### reaction

无 setter
放射状反应动画的视觉值。

某些控件对用户输入具有放射状墨水反应效果，该动画控制这些墨水反应的进度。

要绘制实际的放射状反应效果，可以使用 [ToggleablePainter.paintRadialReaction]。

### reactionAnimationDuration

无 setter
如果使用 [ToggleablePainter.paintRadialReaction] 绘制放射状反应效果，圆形墨水响应扩展到全尺寸所需的时间。

### reactionController

无 setter
供子类用于控制放射状反应动画。

某些控件对用户输入具有放射状墨水反应效果，该动画控制器可用于启动或停止这些墨水反应。

要绘制实际的放射状反应效果，可以使用 [ToggleablePainter.paintRadialReaction]。

### reactionFocusFade

无 setter
控制因焦点变化而产生的放射状反应不透明度动画。

某些控件对焦点具有放射状墨水反应效果，该动画控制这些墨水反应的淡入淡出。

要绘制实际的放射状反应效果，可以使用 [ToggleablePainter.paintRadialReaction]。

### reactionHoverFade

无 setter
控制因悬停变化而产生的放射状反应不透明度动画。

某些控件对指针悬停具有放射状墨水反应效果，该动画控制这些墨水反应的淡入淡出。

要绘制实际的放射状反应效果，可以使用 [ToggleablePainter.paintRadialReaction]。

### states

无 setter
描述该 Toggleable 当前的 [WidgetState]。

返回的集合将包含：

- [WidgetState.disabled]，如果 [isInteractive] 为 false
- [WidgetState.hovered]，如果有指针悬停在该 Toggleable 上
- [WidgetState.focused]，如果该 Toggleable 拥有输入焦点
- [WidgetState.selected]，如果 [value] 为 true 或 null

### tristate

无 setter
如果为 true，则 [value] 可以是 true、false 或 null；否则 [value] 必须是 true 或 false。

当 [tristate] 为 true 且 [value] 为 null 时，该控件被视为处于第三种或"不确定"状态。

### value

无 setter
如果该控件为"未激活"状态（未选中、关闭或未选择），则为 false。

如果 value 为 true，则该控件为"激活"状态（已选中、开启或已选择）。如果 tristate 为 true 且 value 为 null，则该控件被视为处于第三种或"不确定"状态。

当该值发生变化时，此对象会启动 [positionController] 和 [position] 动画，将控件的视觉表现动态过渡到新值。

## 实例方法

### animateToValue

```dart
void animateToValue()
```

运行 [position] 动画，使 Toggleable 的外观过渡到与 [value] 匹配的状态。

每当 [value] 发生变化时，都必须调用此方法，以确保 Toggleable 的视觉表现与当前的 [value] 相符。

### buildToggleable

```dart
Widget buildToggleable({
  FocusNode? focusNode,
  ValueChanged<bool>? onFocusChange,
  bool autofocus = false,
  WidgetStateProperty<MouseCursor>? mouseCursor,
  required Size size,
  required CustomPainter painter,
})
```

通常会包装一个 `painter`，该 painter 负责绘制 Toggleable 的实际视觉效果，并配合切换逻辑一起使用。

如果想提供一个 [Widget] 而不是 [CustomPainter]，可以使用 [buildToggleableWithChild]。

如果需要绘制放射状墨水反应效果（例如在 Material Design 中），可以考虑提供一个 [ToggleablePainter] 的子类作为 `painter`，实现绘制该控件放射状墨水反应效果的逻辑。该 painter 通常会用此 mixin 提供的 [reaction]、[position]、[reactionHoverFade] 和 [reactionFocusFade] 动画进行配置，并预期根据这些动画的当前值绘制 Toggleable 的视觉效果。这些动画由此 mixin 触发，用于让 Toggleable 从一个状态过渡到另一个状态。

Material 风格的 Toggleable 必须提供一个 [mouseCursor]，该值会根据 Toggleable 当前的 [WidgetState] 解析出对应的 [MouseCursor]。Cupertino 风格的 Toggleable 可以不提供 [mouseCursor]。如果未提供 [mouseCursor]，则所有 [WidgetState] 下都将使用 [SystemMouseCursors.basic] 作为 [mouseCursor]。

此方法必须在使用此 mixin 的 [State] 类的 [build] 方法中调用。返回的 [Widget] 必须从 build 方法中返回——可能需要先用其他组件包装一层。

### buildToggleableWithChild

```dart
Widget buildToggleableWithChild({
  FocusNode? focusNode,
  ValueChanged<bool>? onFocusChange,
  bool autofocus = false,
  WidgetStateProperty<MouseCursor>? mouseCursor,
  required Widget child,
})
```

通常会包装一个负责绘制 Toggleable 实际视觉效果的子组件，并配合切换逻辑一起使用。

{@template flutter.widgets.ToggleableStateMixin.buildToggleableWithChild}
如果需要绘制放射状墨水反应效果（例如在 Material Design 中），可以考虑为 [CustomPaint] 提供一个 [ToggleablePainter] 的子类作为其 [CustomPaint.painter]，实现绘制该控件放射状墨水反应效果的逻辑。该 painter 通常会用此 mixin 提供的 [ToggleableStateMixin.reaction]、[ToggleableStateMixin.position]、[ToggleableStateMixin.reactionHoverFade] 和 [ToggleableStateMixin.reactionFocusFade] 动画进行配置，并预期根据这些动画的当前值绘制 Toggleable 的视觉效果。这些动画由此 mixin 触发，用于让 Toggleable 从一个状态过渡到另一个状态。
{@endtemplate}

Material 风格的 Toggleable 必须提供一个 [mouseCursor]，该值会根据 Toggleable 当前的 [WidgetState] 解析出对应的 [MouseCursor]。Cupertino 风格的 Toggleable 可以不提供 [mouseCursor]。如果未提供 [mouseCursor]，则所有 [WidgetState] 下都将使用 [SystemMouseCursors.basic] 作为 [mouseCursor]。

此方法必须在使用此 mixin 的 [State] 类的 [build] 方法中调用。返回的 [Widget] 必须从 build 方法中返回——可能需要先用其他组件包装一层。
