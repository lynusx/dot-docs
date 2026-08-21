---
title: AdaptiveTextSelectionToolbar
slug: AdaptiveTextSelectionToolbar-class
---

当前平台上文本选择功能的默认上下文菜单。

{@template material_ui.AdaptiveTextSelectionToolbar.contextMenuBuilders}
通常，会将此组件传给受支持的父组件的 `contextMenuBuilder`，例如：

- [EditableText.contextMenuBuilder]
- [TextField.contextMenuBuilder]
- [CupertinoTextField.contextMenuBuilder]
- [SelectionArea.contextMenuBuilder]
- [SelectableText.contextMenuBuilder]
  {@endtemplate}

另请参阅：

- [EditableText.getEditableButtonItems]，返回当前平台上 [EditableText] 的默认 [ContextMenuButtonItem]。
- [AdaptiveTextSelectionToolbar.getAdaptiveButtons]，根据给定的 [ContextMenuButtonItem] 为当前平台构建按钮组件。
- [CupertinoAdaptiveTextSelectionToolbar]，功能与此组件相同，但仅用于 Cupertino 上下文菜单。
- [TextSelectionToolbar]，Android 平台的默认工具栏。
- [DesktopTextSelectionToolbar]，除 MacOS 外其他桌面平台的默认工具栏。
- [CupertinoTextSelectionToolbar]，iOS 平台的默认工具栏。
- [CupertinoDesktopTextSelectionToolbar]，MacOS 平台的默认工具栏。

## 构造函数

### new

```dart
const AdaptiveTextSelectionToolbar({
  super.key,
  required List<Widget>? children,
  required TextSelectionToolbarAnchors anchors,
})
```

创建一个 [AdaptiveTextSelectionToolbar] 实例，使用给定的 [children]。

另请参阅：

{@template material_ui.AdaptiveTextSelectionToolbar.buttonItems}

- [AdaptiveTextSelectionToolbar.buttonItems]，接受一个 [ContextMenuButtonItem] 列表，而不是 [children] 组件。
  {@endtemplate}
  {@template material_ui.AdaptiveTextSelectionToolbar.editable}
- [AdaptiveTextSelectionToolbar.editable]，为可编辑字段构建默认子组件。
  {@endtemplate}
  {@template material_ui.AdaptiveTextSelectionToolbar.editableText}
- [AdaptiveTextSelectionToolbar.editableText]，为 [EditableText] 构建默认子组件。
  {@endtemplate}
  {@template material_ui.AdaptiveTextSelectionToolbar.selectable}
- [AdaptiveTextSelectionToolbar.selectable]，为可选择但不可编辑的内容构建默认子组件。
  {@endtemplate}

### buttonItems

```dart
const AdaptiveTextSelectionToolbar.buttonItems({
  super.key,
  required List<ContextMenuButtonItem>? buttonItems,
  required TextSelectionToolbarAnchors anchors,
})
```

创建一个 [AdaptiveTextSelectionToolbar] 实例，其子组件将根据给定的 [buttonItems] 构建。

另请参阅：

{@template material_ui.AdaptiveTextSelectionToolbar.new}

- [AdaptiveTextSelectionToolbar.new]，直接接受一个组件列表作为子组件。
  {@endtemplate}
  {@macro material_ui.AdaptiveTextSelectionToolbar.editable}
  {@macro material_ui.AdaptiveTextSelectionToolbar.editableText}
  {@macro material_ui.AdaptiveTextSelectionToolbar.selectable}

### editable

```dart
AdaptiveTextSelectionToolbar.editable({
  super.key,
  required ClipboardStatus clipboardStatus,
  required VoidCallback? onCopy,
  required VoidCallback? onCut,
  required VoidCallback? onPaste,
  required VoidCallback? onSelectAll,
  required VoidCallback? onLookUp,
  required VoidCallback? onSearchWeb,
  required VoidCallback? onShare,
  required VoidCallback? onLiveTextInput,
  required TextSelectionToolbarAnchors anchors,
})
```

创建一个 [AdaptiveTextSelectionToolbar] 实例，为可编辑字段提供默认子组件。

如果某个 on\* 回调参数为 null，则不会构建其对应的按钮。

这些回调仅在其对应按钮被激活时才会调用。例如，只有当用户点击上下文菜单中的"粘贴"按钮时才会调用 `onPaste`，而用户使用键盘粘贴时不会调用。

另请参阅：

{@macro material_ui.AdaptiveTextSelectionToolbar.new}
{@macro material_ui.AdaptiveTextSelectionToolbar.editableText}
{@macro material_ui.AdaptiveTextSelectionToolbar.buttonItems}
{@macro material_ui.AdaptiveTextSelectionToolbar.selectable}

### editableText

```dart
AdaptiveTextSelectionToolbar.editableText({
  super.key,
  required EditableTextState editableTextState,
})
```

创建一个 [AdaptiveTextSelectionToolbar] 实例，为 [EditableText] 提供默认子组件。

另请参阅：

{@macro material_ui.AdaptiveTextSelectionToolbar.new}
{@macro material_ui.AdaptiveTextSelectionToolbar.editable}
{@macro material_ui.AdaptiveTextSelectionToolbar.buttonItems}
{@macro material_ui.AdaptiveTextSelectionToolbar.selectable}

### selectable

```dart
AdaptiveTextSelectionToolbar.selectable({
  super.key,
  required VoidCallback onCopy,
  required VoidCallback onSelectAll,
  required VoidCallback? onShare,
  required SelectionGeometry selectionGeometry,
  required TextSelectionToolbarAnchors anchors,
})
```

创建一个 [AdaptiveTextSelectionToolbar] 实例，为可选择但不可编辑的内容提供默认子组件。

另请参阅：

{@macro material_ui.AdaptiveTextSelectionToolbar.new}
{@macro material_ui.AdaptiveTextSelectionToolbar.buttonItems}
{@macro material_ui.AdaptiveTextSelectionToolbar.editable}
{@macro material_ui.AdaptiveTextSelectionToolbar.editableText}

### selectableRegion

```dart
AdaptiveTextSelectionToolbar.selectableRegion({
  super.key,
  required SelectableRegionState selectableRegionState,
})
```

创建一个 [AdaptiveTextSelectionToolbar] 实例，为 [SelectableRegion] 提供默认子组件。

另请参阅：

{@macro material_ui.AdaptiveTextSelectionToolbar.new}
{@macro material_ui.AdaptiveTextSelectionToolbar.buttonItems}
{@macro material_ui.AdaptiveTextSelectionToolbar.editable}
{@macro material_ui.AdaptiveTextSelectionToolbar.editableText}
{@macro material_ui.AdaptiveTextSelectionToolbar.selectable}

## 静态方法

### getAdaptiveButtons

```dart
Iterable<Widget> getAdaptiveButtons(
  BuildContext context,
  List<ContextMenuButtonItem> buttonItems,
)
```

返回一个组件列表，该列表通过将 [buttonItems] 转换为当前平台的默认上下文菜单按钮生成。

当需要为给定平台构建具有默认按钮外观的文本选择工具栏，但工具栏和/或按钮的操作及标签可能是自定义的时，此方法很有用。

<callout-box>

此示例演示如何使用 `getAdaptiveButtons` 在自定义工具栏中生成默认按钮组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/context_menu/editable_text_toolbar_builder.2.dart#body}

</callout-box>

另请参阅：

- [CupertinoAdaptiveTextSelectionToolbar.getAdaptiveButtons]，是此类的 Cupertino 对应版本，仅构建 Cupertino 按钮。

### getButtonLabel

```dart
String getButtonLabel(
  BuildContext context,
  ContextMenuButtonItem buttonItem,
)
```

返回任意平台上给定 [ContextMenuButtonType] 按钮的默认按钮标签字符串。

## 实例属性

### anchors

{@macro cupertino_ui.AdaptiveTextSelectionToolbar.anchors}

### buttonItems

{@template material_ui.AdaptiveTextSelectionToolbar.buttonItems}
将被转换为当前平台正确按钮组件的 [ContextMenuButtonItem]。
{@endtemplate}

### children

工具栏的子组件，通常是按钮。
