---
title: AppLifecycleListener
slug: AppLifecycleListener-class
---

用于监听应用生命周期变化的监听器。

要监听应用退出请求，并决定应用在收到退出请求时是否应该退出，可创建一个 [AppLifecycleListener] 并设置 [onExitRequested] 回调。

要监听应用生命周期状态的变化，可定义 [onStateChange] 回调。关于各个状态的详情，参见 [AppLifecycleState] 枚举。

每次状态变化都会调用 [onStateChange] 回调；如果发生了某个具体的状态转换（[onResume]、[onInactive] 等所代表的转换），对应的回调也会被调用。

状态变化会按照下图所描述的状态机进行：

![Diagram of the application lifecycle defined by the AppLifecycleState enum](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/app_lifecycle.png)

该状态机的初始状态是 [AppLifecycleState.detached]，箭头表示有效的状态转换。蓝色的转换仅在 iOS 和 Android 上发生。

{@tool dartpad}
本示例展示应用如何监听应用状态的变化。

** See code in examples/api/lib/widgets/app_lifecycle_listener/app_lifecycle_listener.0.dart **
{@end-tool}

{@tool dartpad}
本示例展示应用如何选择中止退出请求，而不是服从该请求。

** See code in examples/api/lib/widgets/app_lifecycle_listener/app_lifecycle_listener.1.dart **
{@end-tool}

另请参阅：

- [ServicesBinding.exitApplication]，调用该函数可请求应用退出。
- [WidgetsBindingObserver.didRequestAppExit]，该类用来接收退出请求的处理函数。
- [WidgetsBindingObserver.didChangeAppLifecycleState]，该类用来接收生命周期状态变化的处理函数。

## 构造函数

### new

```dart
AppLifecycleListener({
  WidgetsBinding? binding,
  VoidCallback? onResume,
  VoidCallback? onInactive,
  VoidCallback? onHide,
  VoidCallback? onShow,
  VoidCallback? onPause,
  VoidCallback? onRestart,
  VoidCallback? onDetach,
  AppExitRequestCallback? onExitRequested,
  ValueChanged<AppLifecycleState>? onStateChange,
})
```

创建一个 [AppLifecycleListener]。

## 实例属性

### binding

用于监听应用生命周期事件的 [WidgetsBinding]。

通常设为 [WidgetsBinding.instance]，但在测试或其他特殊绑定场景下可替换为其他值。

默认值为 [WidgetsBinding.instance]。

### onDetach

应用已退出、并将所有宿主视图从引擎分离时调用的回调。

该回调仅在 iOS 和 Android 上会被调用。

### onExitRequested

用于在退出可取消的情况下询问应用是否允许退出的回调。

应用退出并非总是可取消的，但在可取消时，该函数会在退出发生之前被调用。

响应 [AppExitResponse.exit] 会继续终止流程，响应 [AppExitResponse.cancel] 则会取消终止。如果终止未被取消，应用会立即退出。

### onHide

应用被隐藏时调用的回调。

在移动平台上，这通常发生在应用即将被前台的另一个应用替换之前。

在桌面平台上，这发生在应用因被最小化或以其他方式隐藏了其所有视图而被隐藏之前。

在 Web 上，这发生在某个窗口（或标签页）被隐藏之前。

### onInactive

应用失去输入焦点时调用的回调。

在移动平台上，这可能发生在通话期间或系统对话框可见时。

在桌面平台上，这发生在应用中的所有视图都已失去输入焦点、但该应用至少还有一个视图仍然可见时。

在 Web 上，这发生在窗口（或标签页）失去输入焦点时。

### onPause

应用被暂停时调用的回调。

在移动平台上，这发生在应用即将被另一个应用替换之前。

在桌面平台和 Web 上，该函数不会被调用。

### onRestart

应用从暂停状态恢复时调用的回调。

在移动平台上，这发生在该应用即将成为活动应用之前。

在桌面平台和 Web 上，该函数不会被调用。

### onResume

应用中某个视图获得输入焦点时调用的回调。

调用该回调表示应用正进入可见、活动并接受用户输入的状态。

### onShow

应用被显示时调用的回调。

在移动平台上，这通常发生在应用即将替换前台的另一个应用之前。

在桌面平台上，这发生在应用因被最小化等方式隐藏之后、即将重新显示其至少一个视图之前。

在 Web 上，这发生在某个窗口（或标签页）即将显示之前。

### onStateChange

每当状态发生变化时调用，并传入新状态。

## 实例方法

### dispose

```dart
void dispose()
```

当该监听器不再使用时调用。

调用 [dispose] 后不要再使用该对象。

如果子类重写了 [dispose]，必须在其中调用此方法。
