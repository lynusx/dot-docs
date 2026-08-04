---
title: CupertinoTextSelectionControls
slug: CupertinoTextSelectionControls-class
---

iOS Cupertino styled text selection controls.

The [cupertinoTextSelectionControls] global variable has a suitable instance of this class.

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
Builder for iOS text selection edges.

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
Builder for iOS-style copy/paste text selection toolbar.

### getHandleAnchor

```dart
Offset getHandleAnchor(
  TextSelectionHandleType type,
  double textLineHeight,
)
```

override
Gets anchor for cupertino-style text selection handles.

See [TextSelectionControls.getHandleAnchor].

### getHandleSize

```dart
Size getHandleSize(double textLineHeight)
```

override
Returns the size of the Cupertino handle.

