---
title: DesktopTextSelectionToolbarButton
slug: DesktopTextSelectionToolbarButton-class
---

用于 Material 桌面端文本选择工具栏的 [TextButton]。

## 构造函数

### new

```dart
const DesktopTextSelectionToolbarButton({
  super.key,
  required VoidCallback? onPressed,
  required Widget child,
})
```

创建一个 DesktopTextSelectionToolbarButton 实例。

### text

```dart
DesktopTextSelectionToolbarButton.text({
  super.key,
  required BuildContext context,
  required VoidCallback? onPressed,
  required String text,
})
```

创建一个 [DesktopTextSelectionToolbarButton] 实例,其子组件是一个按 Material 文本选择工具栏样式呈现的 [Text] 组件。

## 实例属性

### child

{@macro material_ui.TextSelectionToolbarTextButton.child}

### onPressed

{@macro material_ui.TextSelectionToolbarTextButton.onPressed}
