---
title: debugIsLocalCreationLocation
slug: debugIsLocalCreationLocation-function
---

```dart
bool debugIsLocalCreationLocation(Object object)
```

Returns if an object is user created.

This always returns false if it is not called in debug mode.

{@macro flutter.widgets.WidgetInspectorService.getChildrenSummaryTree}

Currently is local creation locations are only available for [Widget] and [Element].

