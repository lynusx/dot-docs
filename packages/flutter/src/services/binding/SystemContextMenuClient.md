---
title: SystemContextMenuClient
slug: SystemContextMenuClient-mixin
---

一个接口，用于从引擎接收与系统上下文菜单相关的调用。

目前仅在 iOS 16 及以上版本支持。

另请参阅：

- [SystemContextMenuController]，它使用此接口提供一种功能完备的方式来控制系统上下文菜单。
- [ServicesBinding.systemContextMenuClient]，可以设为一个 [SystemContextMenuClient] 以注册它来接收事件，或设为 null 以取消注册。
- [MediaQuery.maybeSupportsShowingSystemContextMenu]，指示是否支持系统上下文菜单。
- [SystemContextMenu]，提供用于显示系统上下文菜单的组件接口。

## 实例方法

### handleCustomContextMenuAction

```dart
void handleCustomContextMenuAction(String actionId)
```

在触发自定义上下文菜单操作时调用。

### handleSystemHide

```dart
void handleSystemHide()
```

处理系统隐藏上下文菜单的情况。

只会在与 [ServicesBinding.systemContextMenuClient] 关联的单个活动实例上调用。
