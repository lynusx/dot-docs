---
title: CloseButtonIcon
slug: CloseButtonIcon-class
---

一个适合当前 [TargetPlatform] 的“关闭”图标。

当前平台通过查询环境中的 [Theme] 来确定。

另请参阅：

- [CloseButton]，一个包含 [CloseButtonIcon] 的 [IconButton]，会调用 [Navigator.maybePop] 返回上一个路由。
- [IconButton]，用于创建带图标按钮的更通用组件。
- [Icon]，一个 Material Design 图标。
- [ThemeData.platform]，用于指定当前平台。

## 构造函数

### new

```dart
const CloseButtonIcon({super.key})
```

创建一个图标，根据当前平台（从 [Theme] 获取）显示合适的“关闭”图像。
