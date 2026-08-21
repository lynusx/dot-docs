---
title: DesktopTextSelectionControls
slug: DesktopTextSelectionControls-class
---

桌面端 Material 风格的文本选择控件。

[desktopTextSelectionControls] 全局变量持有该类的一个合适实例。

## 实例方法

### buildHandle

```dart
Widget buildHandle(
  BuildContext context,
  TextSelectionHandleType type,
  double textLineHeight, [
  VoidCallback? onTap,
])
```

override
构建文本选择手柄，但桌面端没有手柄。

### buildToolbar

```dart
Widget buildToolbar(
  BuildContext context,
  Rect globalEditableRegion,
  double textLineHeight,
  Offset selectionMidpoint,
  List<TextSelectionPoint> endpoints,
  TextSelectionDelegate delegate,
  ValueListenable<ClipboardStatus>? clipboardStatus,
  Offset? lastSecondaryTapDownPosition,
)
```

override
Material 风格桌面端复制/粘贴文本选择工具栏的构建器。

### getHandleAnchor

```dart
Offset getHandleAnchor(
  TextSelectionHandleType type,
  double textLineHeight,
)
```

override
获取文本选择手柄的位置，但桌面端没有手柄。

### getHandleSize

```dart
Size getHandleSize(double textLineHeight)
```

override
桌面端没有文本选择手柄。
