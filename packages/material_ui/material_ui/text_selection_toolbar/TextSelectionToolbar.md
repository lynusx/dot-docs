---
title: TextSelectionToolbar
slug: TextSelectionToolbar-class
---

功能完备的 Material 风格文本选择工具栏。

会尝试将自身定位在 [anchorAbove] 上方，如果放不下，则定位在 [anchorBelow] 下方。

如果有子项在菜单中放不下，会自动创建一个溢出菜单。

另请参阅：

- [AdaptiveTextSelectionToolbar]，它会根据当前平台构建工具栏。
- [CupertinoTextSelectionToolbar]，与此类似，但构建的是 iOS 风格的工具栏。

## 构造函数

### new

```dart
const TextSelectionToolbar({
  super.key,
  required Offset anchorAbove,
  required Offset anchorBelow,
  ToolbarBuilder toolbarBuilder = _defaultToolbarBuilder,
  required List<Widget> children,
})
```

创建一个 TextSelectionToolbar 实例。

## 静态属性

### kHandleSize

文本选择手柄的大小。

另请参阅：

- [SpellCheckSuggestionsToolbar]，它会引用此值来计算工具栏与锚点之间的内边距。

### kToolbarContentDistanceBelow

工具栏与锚点之间的内边距。

## 实例属性

### anchorAbove

{@macro cupertino_ui.TextSelectionToolbar.anchorAbove}

### anchorBelow

{@macro cupertino_ui.TextSelectionToolbar.anchorBelow}

### children

{@macro cupertino_ui.TextSelectionToolbar.children}

另请参阅：

- [TextSelectionToolbarTextButton]，它会构建默认的 Material 风格文本选择工具栏文本按钮。

### toolbarBuilder

{@macro cupertino_ui.TextSelectionToolbar.toolbarBuilder}
