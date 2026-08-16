---
title: IOSSystemContextMenuItemLookUp
slug: IOSSystemContextMenuItemLookUp-class
---

为系统内置的查找按钮创建一个 [IOSSystemContextMenuItem] 实例。

只应在选中内容时才出现。

[title] 是可选的，但在发送给平台之前必须指定它。通常应将其设置为 [WidgetsLocalizations.lookUpButtonLabel]。

该操作由平台处理。

另请参阅：

- [SystemContextMenu]，一个可用于显示系统上下文菜单的组件。
- [IOSSystemContextMenuItemDataLookUp]，它为同一个按钮指定了要发送给平台的数据。

## 构造函数

### new

```dart
const IOSSystemContextMenuItemLookUp({String? title})
```

创建一个 [IOSSystemContextMenuItemLookUp] 实例。
