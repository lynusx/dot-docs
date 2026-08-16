---
title: ActivateIntent
slug: ActivateIntent-class
---

一个用于激活当前获得焦点的控件的 [Intent]。

此意图在所有平台上默认绑定到 [LogicalKeyboardKey.space] 键；除 Web 平台外，也绑定到 [LogicalKeyboardKey.enter] 键——在 Web 上，ENTER 键不会切换选中状态。在 Web 上，ENTER 键改为绑定到 [ButtonActivateIntent]。

另请参阅：

- [WidgetsApp.defaultShortcuts]：包含应用中使用的默认快捷键。
- [WidgetsApp.shortcuts]：定义应用中使用的快捷键（默认值为 [WidgetsApp.defaultShortcuts]）。

## 构造函数

### new

```dart
const ActivateIntent()
```

创建一个用于激活当前获得焦点的控件的意图。
