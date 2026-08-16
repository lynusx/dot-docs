---
title: ButtonActivateIntent
slug: ButtonActivateIntent-class
---

一个用于激活当前获得焦点的按钮的 [Intent]。

此意图在 Web 上默认绑定到 [LogicalKeyboardKey.enter] 键——在 Web 上，ENTER 键可用于激活按钮，但不会切换选中状态。所有其他平台都把 [LogicalKeyboardKey.enter] 绑定到 [ActivateIntent]。

另请参阅：

- [WidgetsApp.defaultShortcuts]：包含应用中使用的默认快捷键。
- [WidgetsApp.shortcuts]：定义应用中使用的快捷键（默认值为 [WidgetsApp.defaultShortcuts]）。

## 构造函数

### new

```dart
const ButtonActivateIntent()
```

创建一个意图：如果当前获得焦点的控件是按钮，则激活它。
