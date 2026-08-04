---
title: MaterialTextSelectionControls
slug: MaterialTextSelectionControls-class
---

Android Material styled text selection controls.

The [materialTextSelectionControls] global variable has a suitable instance of this class.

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

override
Builder for material-style text selection handles.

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
Builder for material-style copy/paste text selection toolbar.

### getHandleAnchor

```dart
Offset getHandleAnchor(
  TextSelectionHandleType type,
  double textLineHeight,
)
```

override
Gets anchor for material-style text selection handles.

See [TextSelectionControls.getHandleAnchor].

### getHandleSize

```dart
Size getHandleSize(double textLineHeight)
```

override
Returns the size of the Material handle.

