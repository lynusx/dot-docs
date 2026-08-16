---
title: DevToolsDeepLinkProperty
slug: DevToolsDeepLinkProperty-class
---

用于 DevTools 深链接的调试消息。

该属性的 [value] 是 Flutter DevTools url 的字符串表示形式。

## 构造函数

### new

```dart
DevToolsDeepLinkProperty(String description, String url)
```

创建一个用于显示 Flutter DevTools 深链接的诊断属性。

该属性的 [value] 会返回 Flutter DevTools 深链接的数据映射，其中包括完整的 `url`、Flutter DevTools 的 `screenId`，以及该诊断信息在 Flutter DevTools 中引用的 `objectId`。
