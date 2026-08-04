---
title: PopEntry
slug: PopEntry-class
---

Allows listening to and preventing pops.

Can be registered in [ModalRoute] to listen to pops with [onPopInvokedWithResult] or to enable/disable them with [canPopNotifier].

See also:

- [PopScope], which provides similar functionality in a widget.
- [ModalRoute.registerPopEntry], which unregisters instances of this.
- [ModalRoute.unregisterPopEntry], which unregisters instances of this.

## 实例属性

### canPopNotifier
no setter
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

