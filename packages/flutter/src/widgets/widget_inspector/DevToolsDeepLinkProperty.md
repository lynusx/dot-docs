---
title: DevToolsDeepLinkProperty
slug: DevToolsDeepLinkProperty-class
---

Debugging message for DevTools deep links.

The [value] for this property is a string representation of the Flutter DevTools url.

## 构造函数

### new

```dart
DevToolsDeepLinkProperty(String description, String url)
```

Creates a diagnostics property that displays a deep link to Flutter DevTools.

The [value] of this property will return a map of data for the Flutter DevTools deep link, including the full `url`, the Flutter DevTools `screenId`, and the `objectId` in Flutter DevTools that this diagnostic references.

