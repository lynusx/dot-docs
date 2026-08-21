---
title: InkResponse
slug: InkResponse-class
---

[Material]（材质）区域中响应触摸的一块区域。其形状可配置，也可配置是否裁剪超出自身边界的水波纹。

如果需要一个专用于矩形区域、且始终裁剪水波纹的变体组件，请参阅 [InkWell]。

[InkResponse] 组件在响应点击时会同时做两件事：

- 开始为一个 _高亮效果_ 添加动画。高亮的形状由 [highlightShape] 决定。如果该属性为 [BoxShape.circle]（默认值），则高亮是一个居中于 [InkResponse] 内、大小固定的圆形。如果为 [BoxShape.rectangle]，则高亮是一个与 [InkResponse] 自身大小相同的方框，除非提供了 [getRectCallback]，此时该回调决定矩形的范围。高亮的颜色由 [highlightColor] 设置。

- 与此同时，还会为一个 _水波纹_ 添加动画。这是一个初始以点击位置为中心不断扩大的圆形。如果这是一个 [containedInkWell]，水波纹会一边保持在点击位置为中心，一边扩大到 [radius] 指定的大小。否则，水波纹会随着扩大逐渐移动到方框的中心。

以下两幅示意图展示了当 [highlightShape] 为 [BoxShape.circle]（默认值）且 [containedInkWell] 为 false（同样是默认值）时，点击 [InkResponse] 的效果。

第一幅示意图展示了 [InkResponse] 相对较大时的效果：

![高亮是一个居中于方框内的圆盘，比子组件小。](https://flutter.github.io/assets-for-api-docs/assets/material/ink_response_large.png)

第二幅示意图展示了 [InkResponse] 较小时的效果：

![高亮是一个溢出方框、以子组件为中心的圆盘。](https://flutter.github.io/assets-for-api-docs/assets/material/ink_response_small.png)

从这些示意图中要注意的重点是，水波纹会自然地超出组件的边界（因为 [containedInkWell] 为 false）。

下图展示了 [InkResponse] 的 [highlightShape] 为 [BoxShape.rectangle]、且 [containedInkWell] 设为 true 时的效果，这也是 [InkWell] 所使用的取值。

![高亮是一个与方框大小相同的矩形。](https://flutter.github.io/assets-for-api-docs/assets/material/ink_well.png)

[InkResponse] 组件的祖先节点中必须有一个 [Material] 组件。墨水反馈实际上就绘制在这个 [Material] 组件上。这与 Material Design 的设计理念相符：正是 [Material] 本身通过扩散墨水来响应触摸。

如果某个组件直接使用此类，应在其 build 函数的开头加入以下这行代码，以调用 [debugCheckHasMaterial]：

```dart
assert(debugCheckHasMaterial(context));
```

## 疑难排解

### 水波纹不可见！

如果在 [Material] 组件和 [InkResponse] 组件之间存在不透明的图形（例如使用 [Container]、[Image] 或 [DecoratedBox] 绘制），那么水波纹将不可见，因为它会被这个不透明图形遮挡。这是因为水波纹是绘制在底层的 [Material] 本身上的，就像墨水在材质内部扩散一样。

可以用 [Ink] 组件替代 [Image]、[Container] 或 [DecoratedBox]，以确保图像或装饰同样绘制在 [Material] 本身上，位于墨水层的下方。

如果由于某些原因无法这样做，例如正在使用不透明的 [CustomPaint] 组件，可以考虑改用第二个 [Material]，将其置于不透明组件之上、[InkResponse] 之下（作为水波纹响应区的祖先节点）。可以使用 [MaterialType.transparency] 这种材质类型来实现这一点。

另请参阅：

- [GestureDetector]（手势检测器），用于在不需要水波纹的情况下监听手势。
- [ElevatedButton] 和 [TextButton]，Material Design 中的两种按钮。
- [IconButton]，它将 [InkResponse] 与 [Icon] 结合在一起。

## 构造函数

### new

```dart
const InkResponse({
  super.key,
  Widget? child,
  GestureTapCallback? onTap,
  GestureTapDownCallback? onTapDown,
  GestureTapUpCallback? onTapUp,
  GestureTapCallback? onTapCancel,
  GestureTapCallback? onDoubleTap,
  GestureLongPressCallback? onLongPress,
  GestureLongPressUpCallback? onLongPressUp,
  GestureTapCallback? onSecondaryTap,
  GestureTapUpCallback? onSecondaryTapUp,
  GestureTapDownCallback? onSecondaryTapDown,
  GestureTapCallback? onSecondaryTapCancel,
  ValueChanged<bool>? onHighlightChanged,
  ValueChanged<bool>? onHover,
  MouseCursor? mouseCursor,
  bool containedInkWell = false,
  BoxShape highlightShape = BoxShape.circle,
  double? radius,
  BorderRadius? borderRadius,
  ShapeBorder? customBorder,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  WidgetStateProperty<Color?>? overlayColor,
  Color? splashColor,
  InteractiveInkFeatureFactory? splashFactory,
  bool enableFeedback = true,
  bool excludeFromSemantics = false,
  FocusNode? focusNode,
  bool canRequestFocus = true,
  ValueChanged<bool>? onFocusChange,
  bool autofocus = false,
  MaterialStatesController? statesController,
  Duration? hoverDuration,
})
```

创建一个 [Material] 中响应触摸的区域。

祖先节点中必须有一个 [Material] 组件，才能触发墨水反馈效果。

## 实例属性

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### borderRadius

包含矩形的圆角半径。仅当 [highlightShape] 为 [BoxShape.rectangle] 时此属性才生效。

如果为 null，则按 [BorderRadius.zero] 处理。

### canRequestFocus

{@macro flutter.widgets.Focus.canRequestFocus}

### child

树中位于此组件下方的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### containedInkWell

此水波纹响应区是否应裁剪至自身边界内。

该标志同时控制水波纹是否会移动到 [InkResponse] 的中心。如果 [containedInkWell] 为 true，水波纹会一直保持以点击位置为中心。如果为 false，水波纹会在扩大过程中逐渐移动到 [InkResponse] 的中心。

另请参阅：

- [highlightShape]，聚焦、悬停和按下高亮的形状。
- [borderRadius]，当方框为矩形时用于控制圆角。
- [getRectCallback]，当方框为矩形时用于控制其大小和位置。

### customBorder

自定义的裁剪边界。

如果为 null，水波纹响应区将不裁剪其内容。

### enableFeedback

检测到的手势是否应提供声音和（或）触感反馈。

例如在 Android 上，启用反馈后点击会产生咔哒声，长按会产生短促振动。

另请参阅：

- [Feedback]，用于为特定操作提供平台专属的反馈。

### excludeFromSemantics

是否将此组件引入的手势从语义树中排除。

例如，用于显示提示气泡的长按手势通常会被排除，因为提示气泡本身已直接包含在语义树中，若再为其添加手势会导致信息重复。

### focusColor

父组件获得焦点时水波纹响应区的颜色。如果此属性为 null，则使用主题的焦点颜色 [ThemeData.focusColor]。

另请参阅：

- [highlightShape]，聚焦、悬停和按下高亮的形状。
- [hoverColor]，悬停高亮的颜色。
- [splashColor]，水波纹的颜色。
- [splashFactory]，用于定义水波纹的外观。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### highlightColor

按下时水波纹响应区的高亮颜色。如果此属性为 null，则使用主题的高亮颜色 [ThemeData.highlightColor]。

另请参阅：

- [hoverColor]，悬停高亮的颜色。
- [focusColor]，聚焦高亮的颜色。
- [highlightShape]，聚焦、悬停和按下高亮的形状。
- [splashColor]，水波纹的颜色。
- [splashFactory]，用于定义水波纹的外观。

### highlightShape

按下、悬停或聚焦时，围绕该材质区域绘制的高亮所使用的形状（如圆形、矩形）。

按下高亮（见 [highlightColor]）、聚焦高亮（见 [focusColor]）和悬停高亮（见 [hoverColor]）使用相同的形状。

如果形状为 [BoxShape.circle]，高亮会居中于 [InkResponse]。如果形状为 [BoxShape.rectangle]，高亮会填满 [InkResponse]，若指定了 [getRectCallback] 回调，则填满该回调提供的矩形。

另请参阅：

- [containedInkWell]，用于控制裁剪行为。
- [borderRadius]，当方框为矩形时用于控制圆角。
- [highlightColor]，高亮的颜色。
- [getRectCallback]，当方框为矩形时用于控制其大小和位置。

### hoverColor

指针悬停在其上方时水波纹响应区的颜色。如果此属性为 null，则使用主题的悬停颜色 [ThemeData.hoverColor]。

另请参阅：

- [highlightShape]，聚焦、悬停和按下高亮的形状。
- [highlightColor]，按下高亮的颜色。
- [focusColor]，聚焦高亮的颜色。
- [splashColor]，水波纹的颜色。
- [splashFactory]，用于定义水波纹的外观。

### hoverDuration

悬停效果动画的持续时间。

默认值为 50 毫秒。

### mouseCursor

鼠标指针进入或悬停在此组件上方时使用的光标。

{@template material_ui.InkWell.mouseCursor}
如果 [mouseCursor] 是一个 [WidgetStateMouseCursor]，则会通过 [WidgetStateProperty.resolve] 针对以下 [WidgetState] 取值进行解析：

- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。
  {@endtemplate}

如果此属性为 null，则使用 [WidgetStateMouseCursor.adaptiveClickable]。

### onDoubleTap

用户双击此材质区域时调用。

### onFocusChange

{@macro cupertino_ui.inkwell.onFocusChange}

### onHighlightChanged

当此材质区域进入高亮状态或退出高亮状态时调用。

如果该材质区域已进入高亮状态，则传给回调的值为 true；如果已退出高亮状态，则为 false。

如果在手势进行过程中，[onTap]、[onDoubleTap]、[onLongPress] 和 [onLongPressUp] 全部变为 null，那么会触发 [onTapCancel]，并且 [onHighlightChanged] 会在 _构建过程中_ 以 false 值被触发。这意味着，例如在这种情况下无法调用 [State.setState]。

### onHover

指针进入或离开水波纹响应区域时调用。

如果指针已进入此材质区域，则传给回调的值为 true；如果已离开，则为 false。

### onLongPress

用户在此材质区域上长按时调用。

### onLongPressUp

用户在长按按钮后松开手指时调用。

此回调在长按手势结束时触发，具体来说是在用户按住并释放长按之后。它不包含位置详情。

常见用例包括仅在长按完成后才执行某个操作，例如显示上下文菜单或确认一次长按手势。

另请参阅：

- [onLongPress]，在长按手势首次被识别时触发。

### onSecondaryTap

用户使用副按钮点击此材质区域时调用。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。

### onSecondaryTapCancel

用户取消一次在此材质区域上开始的副按钮点击时调用。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。

### onSecondaryTapDown

用户在此材质区域上按下副按钮时调用。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。

### onSecondaryTapUp

用户释放一次在此材质区域上开始的副按钮点击时调用。随后会立即调用 [onSecondaryTap]。

另请参阅：

- [onSecondaryTap]，在此回调之后立即触发的处理程序，不传递关于此次点击的任何详情。
- [kSecondaryButton]，此回调所响应的按钮。

### onTap

用户点击此材质区域时调用。

### onTapCancel

用户取消一次在此材质区域上开始的点击时调用。

### onTapDown

用户在此材质区域上按下时调用。

### onTapUp

用户释放一次在此材质区域上开始的点击时调用。随后会立即调用 [onTap]。

### overlayColor

定义水波纹响应区的聚焦、悬停和水波纹颜色。

这个默认为 null 的属性可用作 [focusColor]、[hoverColor]、[highlightColor] 和 [splashColor] 的替代方案。如果非空，会针对 [WidgetState.focused]、[WidgetState.hovered]、[WidgetState.pressed] 之一进行解析。当父组件可以直接传入自己的 WidgetStateProperty 值来指定叠加层颜色时，使用此属性会比较方便。

根据当前的 Material Design 规范，[WidgetState.pressed] 会触发一次涟漪效果（即水波纹）。[overlayColor] 不会将某个状态映射到 [highlightColor]，因为当前的设计规范中不再单独使用高亮效果。参见 https://material.io/design/interaction/states.html#pressed

如果叠加层颜色为 null 或解析结果为 null，则改用 [focusColor]、[hoverColor]、[splashColor] 及它们各自的默认值。

另请参阅：

- Material Design 关于叠加层颜色及其如何与组件状态对应的规范：<https://material.io/design/interaction/states.html#anatomy>。

### radius

水波纹的半径。

水波纹会扩大到此大小为止。默认情况下，此大小由 [getRectCallback] 提供的矩形大小决定，若未提供则由 [InkResponse] 自身的大小决定。

另请参阅：

- [splashColor]，水波纹的颜色。
- [splashFactory]，用于定义水波纹的外观。

### splashColor

水波纹响应区的水波纹颜色。如果此属性为 null，则使用主题的水波纹颜色 [ThemeData.splashColor]。

另请参阅：

- [splashFactory]，用于定义水波纹的外观。
- [radius]，水波纹的（最大）大小。
- [highlightColor]，高亮的颜色。

### splashFactory

定义水波纹的外观。

默认使用主题的水波纹工厂 [ThemeData.splashFactory] 的取值。

另请参阅：

- [radius]，水波纹的（最大）大小。
- [splashColor]，水波纹的颜色。
- [highlightColor]，高亮的颜色。
- [InkSplash.splashFactory]，定义默认的水波纹效果。
- [InkRipple.splashFactory]，定义一种比默认效果扩散更明显的水波纹。

### statesController

{@template material_ui.inkwell.statesController}
以一组 [WidgetState] 值（如 [WidgetState.pressed] 和 [WidgetState.focused]）来表示此组件的交互式"状态"。

基于此类的子类可以提供自己的 [WidgetStatesController]，并为其添加监听器。它们也可以更新该控制器的 [WidgetStatesController.value]，不过只能在调用 [State.setState] 安全的情况下才能这样做，例如在事件处理程序中。
{@endtemplate}

## 实例方法

### debugCheckContext

```dart
bool debugCheckContext(BuildContext context)
```

断言给定的上下文满足此类的前提条件。

此方法旨在由子类重写，以便为特殊情况定制 [InkResponse] 的行为。例如，[TableRowInkWell] 通过重写此方法来验证该组件是否位于表格中。

### getRectCallback

```dart
RectCallback? getRectCallback(RenderBox referenceBox)
```

用于高亮效果、以及在 [containedInkWell] 为 true 时用于裁剪水波纹效果的矩形。

此方法旨在由子类重写，以便为特殊情况定制 [InkResponse] 的行为。例如，[TableRowInkWell] 通过重写此方法来返回该组件所在表格行对应的矩形。

默认行为是返回 null，这等价于返回 referenceBox 参数的边界框（不过效率略高一些）。
