---
title: InkWell
slug: InkWell-class
---

[Material] 中响应触摸的一块矩形区域。

如果需要一个不裁剪水波纹的变体组件，请参阅 [InkResponse]。

下图展示了使用默认值时点击 [InkWell] 的效果。

![高亮是一个与方框大小相同的矩形。](https://flutter.github.io/assets-for-api-docs/assets/material/ink_well.png)

[InkWell] 组件的祖先节点中必须有一个 [Material] 组件。墨水反馈实际上就绘制在这个 [Material] 组件上。这与 Material Design 的设计理念相符：正是 [Material] 本身通过扩散墨水来响应触摸。

如果某个组件直接使用此类，应在其 build 函数的开头加入以下这行代码，以调用 [debugCheckHasMaterial]：

```dart
assert(debugCheckHasMaterial(context));
```

## 疑难排解

### 水波纹不可见！

如果在 [Material] 组件和 [InkWell] 组件之间存在不透明的图形（例如使用 [Container]、[Image] 或 [DecoratedBox] 绘制），那么水波纹将不可见，因为它会被这个不透明图形遮挡。这是因为水波纹是绘制在底层的 [Material] 本身上的，就像墨水在材质内部扩散一样。

可以用 [Ink] 组件替代 [Image]、[Container] 或 [DecoratedBox]，以确保图像或装饰同样绘制在 [Material] 本身上，位于墨水层的下方。

如果由于某些原因无法这样做，例如正在使用不透明的 [CustomPaint] 组件，可以考虑改用第二个 [Material]，将其置于不透明组件之上、[InkWell] 之下（作为水波纹响应区的祖先节点）。可以使用 [MaterialType.transparency] 这种材质类型来实现这一点。

### InkWell 裁剪不正常

如果想要裁剪一个 InkWell 或任何 [Ink] 组件，需要注意实际负责裁剪的是墨水将被绘制到的那个 [Material]。这意味着不能直接用一个裁剪组件包裹 [Ink] 组件，因为这样会导致 [Material]（以及随之绘制的 [Ink] 组件）未被裁剪。

一个简单的解决办法是有意用 [Material] 包裹想要裁剪的 [Ink] 组件，再用裁剪组件包裹这个 [Material]。示例参见 [Ink]。

### 水波纹没有跟随动画容器的尺寸变化

如果 InkWell 的 [Material] 祖先节点在水波纹扩大过程中改变了尺寸，可能会发现水波纹的裁剪不正确。这一点是无法避免的。

以下是这种情况的一个示例：

<callout-box>

点击容器使其变大。然后，在组件达到最大尺寸之前再次点击并按住，观察水波纹被裁剪的效果。

{@macro material_ui.dartpad_guide}

{@example /example/lib/ink_well/ink_well.0.dart#body}

</callout-box>

如果 InkWell 的底层 [Material]（水波纹在其上渲染）在动画过程中改变了尺寸，InkWell 的水波纹将无法正确更新以适配这种变化。应当避免在尺寸会发生变化的 [Material] 组件内使用 InkWell。

另请参阅：

- [GestureDetector]（手势检测器），用于在不需要水波纹的情况下监听手势。
- [ElevatedButton] 和 [TextButton]，Material Design 中的两种按钮。
- [InkResponse]，[InkWell] 的一种变体，不会强制墨水反馈采用矩形形状。

## 构造函数

### new

```dart
const InkWell({
  super.key,
  Widget? child,
  GestureTapCallback? onTap,
  GestureTapCallback? onDoubleTap,
  GestureLongPressCallback? onLongPress,
  GestureLongPressUpCallback? onLongPressUp,
  GestureTapDownCallback? onTapDown,
  GestureTapUpCallback? onTapUp,
  GestureTapCallback? onTapCancel,
  GestureTapCallback? onSecondaryTap,
  GestureTapUpCallback? onSecondaryTapUp,
  GestureTapDownCallback? onSecondaryTapDown,
  GestureTapCallback? onSecondaryTapCancel,
  ValueChanged<bool>? onHighlightChanged,
  ValueChanged<bool>? onHover,
  MouseCursor? mouseCursor,
  Color? focusColor,
  Color? hoverColor,
  Color? highlightColor,
  WidgetStateProperty<Color?>? overlayColor,
  Color? splashColor,
  InteractiveInkFeatureFactory? splashFactory,
  double? radius,
  BorderRadius? borderRadius,
  ShapeBorder? customBorder,
  bool enableFeedback,
  bool excludeFromSemantics,
  FocusNode? focusNode,
  bool canRequestFocus,
  ValueChanged<bool>? onFocusChange,
  bool autofocus,
  MaterialStatesController? statesController,
  Duration? hoverDuration,
})
```

创建一个水波纹响应区。

祖先节点中必须有一个 [Material] 组件，才能触发墨水反馈效果。
