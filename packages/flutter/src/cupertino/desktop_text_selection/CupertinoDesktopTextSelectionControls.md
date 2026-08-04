---
title: CupertinoDesktopTextSelectionControls
slug: CupertinoDesktopTextSelectionControls-class
---

Desktop Cupertino styled text selection controls.

The [cupertinoDesktopTextSelectionControls] global variable has a suitable instance of this class.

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
Builds the text selection handles, but desktop has none.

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
Builder for the MacOS-style copy/paste text selection toolbar.

### getHandleAnchor

```dart
Offset getHandleAnchor(
  TextSelectionHandleType type,
  double textLineHeight,
)
```

override
Gets the position for the text selection handles, but desktop has none.

### getHandleSize

```dart
Size getHandleSize(double textLineHeight)
```

override
Desktop has no text selection handles.

