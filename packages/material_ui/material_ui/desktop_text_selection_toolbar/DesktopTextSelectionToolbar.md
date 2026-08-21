---
title: DesktopTextSelectionToolbar
slug: DesktopTextSelectionToolbar-class
---

一个 Material 风格的桌面端文本选择工具栏。

通常显示用于文本操作的按钮，例如复制和粘贴文本。

会尝试将其左上角尽可能贴近 [anchor] 定位，同时保持完全位于视口内。

另请参阅：

- [AdaptiveTextSelectionToolbar]：为当前平台构建工具栏。
- [TextSelectionToolbar]：与此类似，但构建的是 Android 风格的工具栏。

## 构造函数

### new

```dart
const DesktopTextSelectionToolbar({
  super.key,
  required Offset anchor,
  required List<Widget> children,
})
```

创建一个 DesktopTextSelectionToolbar 的 const 实例。

## 实例属性

### anchor

{@macro cupertino_ui.DesktopTextSelectionToolbar.anchor}

### children

{@macro cupertino_ui.TextSelectionToolbar.children}

另请参阅：

- [DesktopTextSelectionToolbarButton]：构建默认的 Material 风格桌面端文本选择工具栏文本按钮。
