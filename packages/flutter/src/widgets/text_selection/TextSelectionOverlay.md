---
title: TextSelectionOverlay
slug: TextSelectionOverlay-class
---

为 [RenderEditable] 管理一对文本选择控制柄的对象。

该类是对 [SelectionOverlay] 的封装，用于提供特定于 [RenderEditable] 的 API。若要为自定义组件管理选择控制柄，请改用 [SelectionOverlay]。

## 构造函数

### new

```dart
TextSelectionOverlay({
  required TextEditingValue value,
  required BuildContext context,
  Widget? debugRequiredFor,
  required LayerLink toolbarLayerLink,
  required LayerLink startHandleLayerLink,
  required LayerLink endHandleLayerLink,
  required RenderEditable renderObject,
  TextSelectionControls? selectionControls,
  bool handlesVisible = false,
  required TextSelectionDelegate selectionDelegate,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  VoidCallback? onSelectionHandleTapped,
  ClipboardStatusNotifier? clipboardStatus,
  WidgetBuilder? contextMenuBuilder,
  required TextMagnifierConfiguration magnifierConfiguration,
})
```

创建一个管理选择控制柄的 overlay 条目的对象。

[context] 必须以 [Overlay] 作为祖先节点。

## 实例属性

### context

{@template flutter.widgets.SelectionOverlay.context}
选择 UI 应出现的上下文。

该上下文必须以 [Overlay] 作为祖先节点，因为该对象会将文本选择控制柄显示在那个 [Overlay] 中。
{@endtemplate}

### contextMenuBuilder

{@macro flutter.widgets.EditableText.contextMenuBuilder}

如果未提供，则不会构建上下文菜单。

### handlesAreVisible

无 setter
控制柄当前是否可见。

### handlesVisible

无 setter
选择控制柄是否可见。

如果想要隐藏控制柄，可将其设为 false。使用该属性可以在不重建控制柄的情况下显示或隐藏它们。

默认值为 false。

### magnifierExists

无 setter
{@macro flutter.widgets.SelectionOverlay.magnifierExists}

### magnifierIsVisible

无 setter
{@macro flutter.widgets.SelectionOverlay.magnifierIsVisible}

### renderObject

显示所选文本的可编辑行。

### selectionControls

{@macro flutter.widgets.SelectionOverlay.selectionControls}

### selectionDelegate

{@macro flutter.widgets.SelectionOverlay.selectionDelegate}

### spellCheckToolbarIsVisible

无 setter
拼写检查菜单当前是否可见。

另请参阅：

- [toolbarIsVisible]，表示是否有任意工具栏可见。

### toolbarIsVisible

无 setter
{@macro flutter.widgets.SelectionOverlay.toolbarIsVisible}

另请参阅：

- [spellCheckToolbarIsVisible]，仅表示拼写检查菜单本身是否可见。

### value

无 setter
获取当前值。

## 实例方法

### dispose

```dart
void dispose()
```

{@macro flutter.widgets.SelectionOverlay.dispose}

### hide

```dart
void hide()
```

{@macro flutter.widgets.SelectionOverlay.hide}

### hideHandles

```dart
void hideHandles()
```

{@macro flutter.widgets.SelectionOverlay.hideHandles}

### hideMagnifier

```dart
void hideMagnifier()
```

{@macro flutter.widgets.SelectionOverlay.hideMagnifier}

### hideToolbar

```dart
void hideToolbar()
```

{@macro flutter.widgets.SelectionOverlay.hideToolbar}

### showHandles

```dart
void showHandles()
```

{@macro flutter.widgets.SelectionOverlay.showHandles}

### showMagnifier

```dart
void showMagnifier(Offset positionToShow)
```

{@macro flutter.widgets.SelectionOverlay.showMagnifier}

### showSpellCheckSuggestionsToolbar

```dart
void showSpellCheckSuggestionsToolbar(
  WidgetBuilder spellCheckSuggestionsToolbarBuilder,
)
```

显示带有可供点击替换的拼写错误单词的拼写检查建议的工具栏。

### showToolbar

```dart
void showToolbar()
```

{@macro flutter.widgets.SelectionOverlay.showToolbar}

该方法需要一棵完全布局完成的渲染树（因为它会调用 [RenderBox.localToGlobal]），因此不应在构建或布局阶段调用。

### update

```dart
void update(TextEditingValue newValue)
```

在选区发生变化后更新 overlay。

如果在 [SchedulerBinding.schedulerPhase] 为 [SchedulerPhase.persistentCallbacks] 期间调用此方法，即在构建、布局或绘制阶段（见 [WidgetsBinding.drawFrame]）调用，更新会被延迟到帧后回调阶段进行；否则更新会同步完成。这意味着在构建期间调用该方法是安全的，但如果确实在构建期间调用，UI 要到下一帧（即数十毫秒之后）才会更新。

### updateForScroll

```dart
void updateForScroll()
```

使 overlay 更新其渲染。

该方法用于在 [renderObject] 的文本度量可能已发生变化时调用（例如因为文本被滚动了）。

### updateMagnifier

```dart
void updateMagnifier(Offset positionToShow)
```

{@macro flutter.widgets.SelectionOverlay.updateMagnifier}
