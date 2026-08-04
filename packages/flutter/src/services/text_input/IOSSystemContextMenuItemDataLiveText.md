---
title: IOSSystemContextMenuItemDataLiveText
slug: IOSSystemContextMenuItemDataLiveText-class
---

An [IOSSystemContextMenuItemData] for the system's built-in Live Text (OCR) button.

This button is only available on iOS 15.0+ devices with camera support. It allows the user to scan text from the camera and insert it at the current cursor position.

The title and action are both handled by the platform, and the platform will use its default localized title.

See also:

- [IOSSystemContextMenuItemLiveText], which performs a similar role but at the widget level.
- https://github.com/flutter/flutter/issues/169781

## 构造函数

### new

```dart
const IOSSystemContextMenuItemDataLiveText()
```

Creates an instance of [IOSSystemContextMenuItemDataLiveText].

