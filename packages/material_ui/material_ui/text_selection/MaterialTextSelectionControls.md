---
title: MaterialTextSelectionControls
slug: MaterialTextSelectionControls-class
---

Android Material 风格的文本选择控件。

[materialTextSelectionControls] 全局变量持有此类的一个合适实例。

## 实例方法

### buildHandle

```dart
Widget buildHandle(
  BuildContext context,
  TextSelectionHandleType type,
  double textHeight, [
  VoidCallback? onTap,
])
```

重写
用于构建 Material 风格文本选择手柄的构建方法。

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

重写
用于构建 Material 风格复制/粘贴文本选择工具栏的构建方法。

### getHandleAnchor

```dart
Offset getHandleAnchor(
  TextSelectionHandleType type,
  double textLineHeight,
)
```

重写
获取 Material 风格文本选择手柄的锚点。

参见 [TextSelectionControls.getHandleAnchor]。

### getHandleSize

```dart
Size getHandleSize(double textLineHeight)
```

重写
返回 Material 手柄的大小。
