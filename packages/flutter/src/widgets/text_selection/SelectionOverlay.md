---
title: SelectionOverlay
slug: SelectionOverlay-class
---

管理一对选择控制柄和一个工具栏的对象。

选择控制柄显示在最接近包裹给定 [BuildContext] 的 [Overlay] 中。

## 构造函数

### new

```dart
SelectionOverlay({
  required BuildContext context,
  Widget? debugRequiredFor,
  required TextSelectionHandleType startHandleType,
  required double lineHeightAtStart,
  ValueListenable<bool>? startHandlesVisible,
  ValueChanged<DragStartDetails>? onStartHandleDragStart,
  ValueChanged<DragUpdateDetails>? onStartHandleDragUpdate,
  ValueChanged<DragEndDetails>? onStartHandleDragEnd,
  required TextSelectionHandleType endHandleType,
  required double lineHeightAtEnd,
  ValueListenable<bool>? endHandlesVisible,
  ValueChanged<DragStartDetails>? onEndHandleDragStart,
  ValueChanged<DragUpdateDetails>? onEndHandleDragUpdate,
  ValueChanged<DragEndDetails>? onEndHandleDragEnd,
  ValueListenable<bool>? toolbarVisible,
  required List<TextSelectionPoint> selectionEndpoints,
  required TextSelectionControls? selectionControls,
  required TextSelectionDelegate? selectionDelegate,
  required ClipboardStatusNotifier? clipboardStatus,
  required LayerLink startHandleLayerLink,
  required LayerLink endHandleLayerLink,
  required LayerLink toolbarLayerLink,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  VoidCallback? onSelectionHandleTapped,
  @Deprecated(
    'Use `contextMenuBuilder` in `showToolbar` instead. '
    'This feature was deprecated after v3.3.0-0.5.pre.',
  )
  Offset? toolbarLocation,
  TextMagnifierConfiguration magnifierConfiguration =
      TextMagnifierConfiguration.disabled,
})
```

创建一个管理选择控制柄的 overlay 条目的对象。

[context] 必须以 [Overlay] 作为祖先节点。

## 静态属性

### fadeDuration

控制工具栏和控制柄的淡入淡出动画。

## 实例属性

### clipboardStatus

维护剪贴板的状态，用于判断其内容是否可以粘贴。

由于剪贴板的实际值只能异步检查（见 [Clipboard.getData]），此属性因此非常有用。

### context

{@macro flutter.widgets.SelectionOverlay.context}

### debugRequiredFor

用于说明为何需要 [Overlay] 的调试信息。

### dragStartBehavior

决定拖动起始行为的处理方式。

若设置为 [DragStartBehavior.start]，控制柄的拖动行为将从拖动手势赢得竞技场的位置开始；若设置为 [DragStartBehavior.down]，则从首次检测到按下事件的位置开始。

一般来说，将其设置为 [DragStartBehavior.start] 会使拖动动画更平滑，而设置为 [DragStartBehavior.down] 会让拖动行为的响应感觉更灵敏一些。

默认情况下，拖动起始行为为 [DragStartBehavior.start]。

另请参阅：

- [DragGestureRecognizer.dragStartBehavior]，给出了不同行为的示例。

### endHandleLayerLink

提供给包裹结束选择控制柄位置的 [CompositedTransformTarget] 的对象。

### endHandleType

无 setter
结束选择控制柄的类型。

在控制柄可见时更改该值会导致它们重建。

### endHandlesVisible

结束控制柄是否可见。

如果该值发生变化，结束控制柄会使用 [FadeTransition] 来实现自身在屏幕上的显示与隐藏过渡。

如果该值为 null，结束选择控制柄将始终可见。

### isDraggingEndHandle

无 setter
选区结束控制柄当前是否正被拖动。

### isDraggingStartHandle

无 setter
选区起始控制柄当前是否正被拖动。

### lineHeightAtEnd

无 setter
选区结束处的行高。

该值用于计算结束选择控制柄的大小。

在控制柄可见时更改该值会导致它们重建。

### lineHeightAtStart

无 setter
选区起始处的行高。

该值用于计算起始选择控制柄的大小。

在控制柄可见时更改该值会导致它们重建。

### magnifierConfiguration

放大镜的配置。

默认情况下，[SelectionOverlay] 的 [TextMagnifierConfiguration] 是禁用的。

{@macro flutter.widgets.magnifier.intro}

### magnifierExists

无 setter
{@template flutter.widgets.SelectionOverlay.magnifierExists}
放大镜当前是否存在。

这与 [magnifierIsVisible] 不同：放大镜可能存在于 overlay 中，但并未显示。
{@endtemplate}

### magnifierIsVisible

无 setter
{@template flutter.widgets.SelectionOverlay.magnifierIsVisible}
放大镜当前是否可见。
{@endtemplate}

### onEndHandleDragEnd

在用户拖动结束选择控制柄后松开手指时调用。

### onEndHandleDragStart

在用户开始拖动结束选择控制柄时调用。

### onEndHandleDragUpdate

在用户将结束选择控制柄拖动到新位置时调用。

### onSelectionHandleTapped

{@template flutter.widgets.SelectionOverlay.onSelectionHandleTapped}
在选择控制柄被点按时可选调用的回调。

文本框使用的 [TextSelectionControls.buildHandle] 实现决定了控制柄的点按“热区”位置，或者该选择控制柄是否支持点按手势。例如，[MaterialTextSelectionControls] 会在选择控制柄的“把手”被点按时调用 [onSelectionHandleTapped]，而 [CupertinoTextSelectionControls] 构建的控制柄不够大以供点按（因为它本就不是设计用来点按的），因此即使被点按也不会调用 [onSelectionHandleTapped]。
{@endtemplate}

### onStartHandleDragEnd

在用户拖动起始选择控制柄后松开手指时调用。

### onStartHandleDragStart

在用户开始拖动起始选择控制柄时调用。

### onStartHandleDragUpdate

在用户将起始选择控制柄拖动到新位置时调用。

### selectionControls

{@template flutter.widgets.SelectionOverlay.selectionControls}
构建文本选择控制柄和工具栏。
{@endtemplate}

### selectionDelegate

{@template flutter.widgets.SelectionOverlay.selectionDelegate}
用于操作所属文本框中当前选区的委托。
{@endtemplate}

### selectionEndpoints

无 setter
选区起点和终点的文本选择位置。

### startHandleLayerLink

提供给包裹起始选择控制柄位置的 [CompositedTransformTarget] 的对象。

### startHandleType

无 setter
起始选择控制柄的类型。

在控制柄可见时更改该值会导致它们重建。

### startHandlesVisible

起始控制柄是否可见。

如果该值发生变化，起始控制柄会使用 [FadeTransition] 来实现自身在屏幕上的显示与隐藏过渡。

如果该值为 null，起始选择控制柄将始终可见。

### toolbarIsVisible

无 setter
{@template flutter.widgets.SelectionOverlay.toolbarIsVisible}
工具栏当前是否可见。

包括文本选择工具栏和拼写检查菜单。
{@endtemplate}

### toolbarLayerLink

提供给包裹文本框的 [CompositedTransformTarget] 的对象。

### toolbarLocation

无 setter
工具栏相对于 [toolbarLayerLink] 位置应绘制的位置。

如果该值为 null，工具栏会根据 [selectionEndpoints] 以及 [context] 的渲染对象的矩形来绘制。

这在桌面设备上于鼠标右键点击位置显示工具栏时很有用。

### toolbarVisible

工具栏是否可见。

如果该值发生变化，工具栏会使用 [FadeTransition] 来实现自身在屏幕上的显示与隐藏过渡。

如果该值为 null，工具栏将始终可见。

## 实例方法

### dispose

```dart
void dispose()
```

{@template flutter.widgets.SelectionOverlay.dispose}
释放该对象并回收资源。
{@endtemplate}

### hide

```dart
void hide()
```

{@template flutter.widgets.SelectionOverlay.hide}
隐藏包括工具栏和控制柄在内的整个 overlay。
{@endtemplate}

### hideHandles

```dart
void hideHandles()
```

{@template flutter.widgets.SelectionOverlay.hideHandles}
通过将控制柄从 overlay 中移除来销毁它们。
{@endtemplate}

### hideMagnifier

```dart
void hideMagnifier()
```

{@template flutter.widgets.SelectionOverlay.hideMagnifier}
隐藏当前的放大镜。

如果没有放大镜，此方法不执行任何操作。
{@endtemplate}

### hideToolbar

```dart
void hideToolbar()
```

{@template flutter.widgets.SelectionOverlay.hideToolbar}
隐藏 overlay 中工具栏部分。

要隐藏整个 overlay，见 [hide]。
{@endtemplate}

### markNeedsBuild

```dart
void markNeedsBuild()
```

如果选择工具栏或控制柄存在，重建它们。

### showHandles

```dart
void showHandles()
```

{@template flutter.widgets.SelectionOverlay.showHandles}
通过将控制柄插入 [context] 的 overlay 中来构建它们。
{@endtemplate}

### showMagnifier

```dart
void showMagnifier(MagnifierInfo initialMagnifierInfo)
```

{@template flutter.widgets.SelectionOverlay.showMagnifier}
显示放大镜，并在调用 [showMagnifier] 时若工具栏正在显示则将其隐藏。此方法在非移动平台上调用是安全的，因为在非移动平台上要么不会提供 magnifierBuilder，要么 magnifierBuilder 会返回 null。

这**不是**判断放大镜是否处于显示状态的权威依据，因为放大镜可能会自行隐藏。如果需要这一信息，请检查 [MagnifierController.shown]。
{@endtemplate}

### showSpellCheckSuggestionsToolbar

```dart
void showSpellCheckSuggestionsToolbar({
  BuildContext? context,
  required WidgetBuilder builder,
})
```

显示带有可供点击替换的拼写错误单词的拼写检查建议的工具栏。

### showToolbar

```dart
void showToolbar({
  BuildContext? context,
  WidgetBuilder? contextMenuBuilder,
})
```

{@template flutter.widgets.SelectionOverlay.showToolbar}
通过将工具栏插入 [context] 的 overlay 中来显示它。
{@endtemplate}

### updateMagnifier

```dart
void updateMagnifier(MagnifierInfo magnifierInfo)
```

{@template flutter.widgets.SelectionOverlay.updateMagnifier}
用新的选区数据更新当前放大镜，使放大镜能够相应地做出响应。

即使放大镜未显示，此方法仍会更新放大镜的位置，因为放大镜可能已自行隐藏，正在等待重新显示的提示。

如果 overlay 中没有放大镜，此方法不执行任何操作。
{@endtemplate}
