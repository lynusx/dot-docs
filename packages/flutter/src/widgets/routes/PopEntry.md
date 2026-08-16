---
title: PopEntry
slug: PopEntry-class
---

允许监听并阻止弹出（pop）操作。

可以注册到 [ModalRoute] 中,通过 [onPopInvokedWithResult] 监听弹出操作,或通过 [canPopNotifier] 启用/禁用弹出操作。

另请参阅：

- [PopScope],它在 widget 中提供了类似的功能。
- [ModalRoute.registerPopEntry],用于注册该类的实例。
- [ModalRoute.unregisterPopEntry],用于取消注册该类的实例。

## 实例属性

### canPopNotifier

无 setter
{@macro flutter.widgets.PopScope.canPop}

## 实例方法

### onPopInvoked

```dart
void onPopInvoked(bool didPop)
```

{@macro flutter.widgets.PopScope.onPopInvokedWithResult}

### onPopInvokedWithResult

```dart
void onPopInvokedWithResult(bool didPop, T? result)
```

{@macro flutter.widgets.PopScope.onPopInvokedWithResult}
