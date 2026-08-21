---
title: SpellCheckSuggestionsToolbar
slug: SpellCheckSuggestionsToolbar-class
---

Android 平台默认的拼写检查建议工具栏。

会尝试将自身定位在 [anchor] 下方，但如果放不下，就会重新调整位置以适配底部视图内边距之上的空间。

另请参阅：

- [CupertinoSpellCheckSuggestionsToolbar]，与此类似，但构建的是 iOS 风格的拼写检查工具栏。

## 构造函数

### new

```dart
const SpellCheckSuggestionsToolbar({
  super.key,
  required Offset anchor,
  required List<ContextMenuButtonItem> buttonItems,
})
```

构造一个 [SpellCheckSuggestionsToolbar]。

[buttonItems] 不得包含超过四个条目，通常是三条建议加一个删除按钮。

### editableText

```dart
SpellCheckSuggestionsToolbar.editableText({
  super.key,
  required EditableTextState editableTextState,
})
```

构造一个带有 [EditableText] 默认子组件的 [SpellCheckSuggestionsToolbar]。

另请参阅：

- [CupertinoSpellCheckSuggestionsToolbar.editableText]，与此类似，但构建的是 iOS 风格的工具栏。

## 静态方法

### buildButtonItems

```dart
List<ContextMenuButtonItem>? buildButtonItems(
  EditableTextState editableTextState,
)
```

根据可用的拼写检查建议，为工具栏构建按钮条目。

### getToolbarAnchor

```dart
Offset getToolbarAnchor(TextSelectionToolbarAnchors anchors)
```

确定工具栏将锚定到的 Offset。

## 实例属性

### anchor

{@template material_ui.SpellCheckSuggestionsToolbar.anchor}
工具栏会尝试将自身定位在该焦点下方。
{@endtemplate}

### buttonItems

将被转换为对应按钮组件、并显示在拼写检查建议工具栏中的 [ContextMenuButtonItem] 列表。

不得包含超过四个条目，通常是三条建议加一个删除按钮。

另请参阅：

- [AdaptiveTextSelectionToolbar.buttonItems]，用于构建文本选择工具栏按钮的 [ContextMenuButtonItem] 列表。
- [CupertinoSpellCheckSuggestionsToolbar.buttonItems]，用于构建 Cupertino 风格拼写检查建议工具栏的 [ContextMenuButtonItem] 列表。
