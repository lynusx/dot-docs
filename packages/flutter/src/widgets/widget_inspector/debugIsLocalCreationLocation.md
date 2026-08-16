---
title: debugIsLocalCreationLocation
slug: debugIsLocalCreationLocation-function
---

```dart
bool debugIsLocalCreationLocation(Object object)
```

返回某个对象是否为用户创建。

如果不是在调试模式下调用，该函数始终返回 false。

{@macro flutter.widgets.WidgetInspectorService.getChildrenSummaryTree}

目前，本地创建位置信息仅对 [Widget] 和 [Element] 可用。
