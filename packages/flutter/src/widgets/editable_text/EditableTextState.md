---
title: EditableTextState
slug: EditableTextState-class
---

[EditableText] 的状态。

## 实例属性

### clipboardStatus

检测剪贴板是否可以粘贴。

### contextMenuAnchors

无 setter
{@template flutter.widgets.EditableText.getAnchors}
返回默认上下文菜单的锚点。
{@endtemplate}

另请参阅：

- [contextMenuButtonItems]，为默认上下文菜单按钮提供 [ContextMenuButtonItem]。

### contextMenuButtonItems

无 setter
返回一组 [ContextMenuButtonItem]，表示该平台上 [EditableText] 默认选择菜单中的按钮。

另请参阅：

- [EditableText.getEditableButtonItems]，执行类似的角色，但适用于任何可编辑字段，而不仅仅是 EditableText。
- [SystemContextMenu.getDefaultItems]，执行类似的角色，但适用于系统渲染的上下文菜单。
- [SelectableRegionState.contextMenuButtonItems]，执行类似的角色，但适用于可选中但不可编辑的内容。
- [contextMenuAnchors]，为默认上下文菜单提供锚点。
- [AdaptiveTextSelectionToolbar]，用于构建工具栏本身，可通过 [AdaptiveTextSelectionToolbar.buttonItems] 传入 [ContextMenuButtonItem] 列表。
- [AdaptiveTextSelectionToolbar.getAdaptiveButtons]，根据给定的 [ContextMenuButtonItem] 为当前平台构建按钮组件。

### cursorBlinkInterval

无 setter
光标闪烁间隔（光标处于"开"状态或"关"状态的时长）。一个完整的光标闪烁周期是该值的两倍（一半时间开，一半时间关）。

### cursorCurrentlyVisible

无 setter
此刻闪烁光标是否实际可见（由于光标处于闪烁状态，一半时间它是隐藏的）。

### renderEditable

该组件后代的渲染器。

此属性通常用于在 [RenderEditable.ignorePointer] 为 true 时将输入手势通知给渲染器。

### selectionOverlay

无 setter
文本选择手柄的当前状态。

### spellCheckConfiguration

无 setter
决定如何执行拼写检查的配置。

如果可能，当未另行指定 [SpellCheckService] 时，此配置会包含一个默认值。

另请参阅：

- [DefaultSpellCheckService]，默认使用的拼写检查服务。

### spellCheckEnabled

无 setter
是否启用了拼写检查。

当为该组件指定了 [SpellCheckConfiguration] 时，拼写检查即被启用。

### spellCheckResults

文本输入最新的拼写检查结果。

这些结果会通过 [SpellCheckService] 的拼写检查调用来更新，并被该组件用于构建文本输入的 [TextSpan] 树，以及拼写错误单词替换建议的菜单。

## 实例方法

### beginBatchEdit

```dart
void beginBatchEdit()
```

开始一次新的批量编辑，在此期间对文本编辑值所做的新更新不会发送给平台文本输入插件。

批量编辑可以嵌套。当最外层的批量编辑结束时，如果检测到变化，[endBatchEdit] 会尝试将 [currentTextEditingValue] 发送给文本输入插件。

### buildTextSpan

```dart
TextSpan buildTextSpan()
```

根据当前编辑值构建 [TextSpan]。

默认情况下会使组字范围内的文本呈现为带下划线的样式。子类可以重写此方法以自定义文本外观。

### buttonItemsForToolbarOptions

```dart
List<ContextMenuButtonItem>? buttonItemsForToolbarOptions([
  TargetPlatform? targetPlatform,
])
```

返回给定 [ToolbarOptions] 对应的 [ContextMenuButtonItem]。

### copySelection

```dart
void copySelection(SelectionChangedCause cause)
```

重写
将当前选区复制到 [Clipboard]。

### cutSelection

```dart
void cutSelection(SelectionChangedCause cause)
```

重写
将当前选区剪切到 [Clipboard]。

### endBatchEdit

```dart
void endBatchEdit()
```

结束由上一次调用 [beginBatchEdit] 所开始的当前批量编辑，如有需要会将 [currentTextEditingValue] 发送给文本输入插件。

如果该 [EditableText] 不处于批量编辑状态，在调试模式下会抛出错误。

### findSuggestionSpanAtCursorIndex

```dart
SuggestionSpan? findSuggestionSpanAtCursorIndex(int cursorIndex)
```

使用二分查找，找到与给定索引匹配的指定 [SuggestionSpan]。

另请参阅：

- [SpellCheckSuggestionsToolbar]，Material 风格的拼写检查建议工具栏，使用此方法为拼写错误的单词在工具栏中渲染正确的建议。

### getGlyphHeights

```dart
({double startGlyphHeight, double endGlyphHeight}) getGlyphHeights()
```

获取给定 [EditableTextState] 中选区起始和末尾处的行高。

另请参阅：

- [TextSelectionToolbarAnchors.getSelectionRect]，依赖此信息。

### hideMagnifier

```dart
void hideMagnifier()
```

隐藏放大镜。

### lookUpSelection

```dart
Future<void> lookUpSelection(SelectionChangedCause cause)
```

查询当前选区，如同 iOS 上编辑菜单里的"查询"按钮。

目前仅在 iOS 上实现。

如果选区为空或已收缩，会抛出错误。

### pasteText

```dart
Future<void> pasteText(SelectionChangedCause cause)
```

重写
从 [Clipboard] 粘贴文本。

### requestKeyboard

```dart
void requestKeyboard()
```

表达与键盘交互的意愿。

如果该控件已经连接到键盘，此函数会请求让键盘可见。否则，此函数会向焦点系统请求获得焦点。如果成功获得焦点，该控件随后会连接到键盘并请求键盘变为可见。

### searchWebForSelection

```dart
Future<void> searchWebForSelection(SelectionChangedCause cause)
```

对当前选区发起网页搜索，如同 iOS 上编辑菜单里的"网页搜索"按钮。

目前仅在 iOS 上实现。

当 'obscureText' 为 true 或选区为空时，此函数不会执行任何操作。

### selectAll

```dart
void selectAll(SelectionChangedCause cause)
```

重写
选中整个文本值。

### shareSelection

```dart
Future<void> shareSelection(SelectionChangedCause cause)
```

为当前选区启动分享界面，如同 iOS 上编辑菜单里的"分享……"按钮。

目前仅在 iOS 和 Android 上实现。

当 'obscureText' 为 true 或选区为空时，此函数不会执行任何操作。

### showMagnifier

```dart
void showMagnifier(Offset positionToShow)
```

如果当前不存在放大镜，则在 `positionToShow` 给定的位置显示放大镜。

如果放大镜已存在，则将其更新到 `positionToShow` 给定的位置。

如果无法显示放大镜（例如选区浮层当前不存在），则不执行任何操作。

### showSpellCheckSuggestionsToolbar

```dart
bool showSpellCheckSuggestionsToolbar()
```

显示工具栏，其中包含可供点击替换的拼写错误单词的拼写检查建议。

### showToolbar

```dart
bool showToolbar()
```

重写
在当前光标位置显示选择工具栏。

如果无法显示工具栏（例如工具栏已经显示，或当前不存在文本选区），返回 `false`。

### toggleToolbar

```dart
void toggleToolbar([bool hideHandles = true])
```

切换工具栏的可见性。
</content>
