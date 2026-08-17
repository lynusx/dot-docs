---
title: ServicesBinding
slug: ServicesBinding-mixin
---

监听平台消息，并将其转发给 [defaultBinaryMessenger]。

[ServicesBinding] 还会注册一个 [LicenseEntryCollector]，用于暴露资源包根目录下 `NOTICES` 文件（或其压缩变体 `NOTICES.Z`）中的许可证信息，并实现 `ext.flutter.evict` 服务扩展（参见 [evict]）。

## 静态属性

### instance

no setter
当前的 [ServicesBinding]（如果已经创建）。

用于访问此混入所暴露的功能。使用此 getter 之前必须先初始化绑定，这通常通过调用 [runApp] 或 [WidgetsFlutterBinding.ensureInitialized] 完成。

### rootIsolateToken

no setter
一个代表根 Isolate 的令牌，用于与后台 Isolate 协同工作。

此属性主要用于配合 [BackgroundIsolateBinaryMessenger.ensureInitialized] 使用，后者将 [RootIsolateToken] 作为参数。从后台 Isolate 执行时会返回 `null`。

### systemContextMenuClient

注册一个 [SystemContextMenuClient]，用于接收引擎发出的系统上下文菜单调用。

要取消注册，将其设为 null 即可。

## 实例属性

### accessibilityFocus

一个可监听对象，在系统上的无障碍焦点发生变化时发出通知。

### channelBuffers

no setter
用于发送消息的底层缓冲与分发机制，这些消息由引擎侧的插件发送给框架侧对应的插件代码。

这暴露了 [dart:ui.channelBuffers] 对象。绑定可以重写此 getter，以拦截对 [ChannelBuffers] 机制的调用（例如用于测试）。

在生产环境中，通常不需要直接访问此对象。消息由 [defaultBinaryMessenger] 接收和分发。此对象主要用于在测试中通过 [ChannelBuffers.push] 方法发送模拟消息（模拟插件向框架发送消息）。

另请参阅：

- [PlatformDispatcher.sendPlatformMessage]，用于从框架向插件发送消息（与 [channelBuffers] 相反的方向）。
- [platformDispatcher]，即 [PlatformDispatcher] 单例。

### defaultBinaryMessenger

no setter
[BinaryMessenger] 的默认实例。

用于从应用向平台发送消息，并跟踪每个通道上注册了哪些处理程序，以便将收到的消息分发给已注册的处理程序。

默认实现返回的 [BinaryMessenger] 会按照消息发送的顺序传递消息。

### keyEventManager

no setter
[KeyEventManager] 的全局单例，在内部用于分发按键消息。

此属性已弃用，即将被移除。请改用 [HardwareKeyboard.addHandler]。

### keyboard

no setter
[HardwareKeyboard] 的全局单例，可用于查询键盘状态。

### restorationManager

no setter
[RestorationManager] 负责在引擎和框架之间同步恢复数据。

关于恢复状态及其在 Flutter 中的组织方式，请参阅 [RestorationManager] 的文档。

要使用不同的 [RestorationManager]，子类可以重写 [createRestorationManager]，该方法会被调用以创建此 getter 所返回的实例。

## 实例方法

### createBinaryMessenger

```dart
BinaryMessenger createBinaryMessenger()
```

创建一个默认的 [BinaryMessenger] 实例，可用于发送平台消息。

许多与平台通信的 Flutter 框架组件都假定消息会以发送时的相同顺序被平台接收。重写此方法时，请确保 [BinaryMessenger] 的实现能保证先进先出（FIFO）的传递顺序。

### createRestorationManager

```dart
RestorationManager createRestorationManager()
```

创建可通过 [restorationManager] 获取的 [RestorationManager] 实例。

子类可以重写此方法，以创建不同的 [RestorationManager]。

### evict

```dart
void evict(String asset)
```

响应 `ext.flutter.evict` 服务扩展时调用。

`flutter` 工具在热重载期间会使用它，以便将磁盘上已更改的图片从缓存中清除。

### exitApplication

```dart
Future<ui.AppExitResponse> exitApplication(
  ui.AppExitType exitType, [
  int exitCode = 0,
])
```

通过调用原生应用的退出应用 API 方法来干净地退出应用。

这与调用 `dart:io` 的 [exit] 函数不同：它会给引擎一个清理资源的机会，使其不会在退出时崩溃，因此调用此方法总是优于调用 [exit]。它还可以选择性地让 [handleRequestAppExit] 的处理程序有机会取消应用退出。

[exitType] 指示要执行的退出类型。对于 [ui.AppExitType.cancelable] 类型的退出，会通过调用 [handleRequestAppExit] 向应用发起查询，应用可以选择取消该退出请求。如果 [exitType] 为 [ui.AppExitType.required]，则应用会立即退出，而不会查询应用。

对于 [ui.AppExitType.cancelable] 类型的退出，返回的响应值是应用关于该退出是否被取消所给出的响应。实际上，该响应永远不会是 [ui.AppExitResponse.exit]，因为等到能够收到结果时，应用早已退出。

可选参数 [exitCode] 会在支持退出码的平台上用作应用的退出码。在其他平台上可能会被忽略。默认值为零。

另请参阅：

- [WidgetsBindingObserver.didRequestAppExit]，可在 [WidgetsBindingObserver] 上重写以接收退出请求的处理程序。

### handleMemoryPressure

```dart
void handleMemoryPressure()
```

当操作系统通知应用出现内存压力情况时调用。

此方法暴露了来自 [SystemChannels.system] 的 `memoryPressure` 通知。

### handleRequestAppExit

```dart
Future<ui.AppExitResponse> handleRequestAppExit()
```

处理在 [SystemChannels.platform] 方法通道上可能收到的任何应用退出请求。

默认返回 [ui.AppExitResponse.exit]。

{@template flutter.services.binding.ServicesBinding.requestAppExit}
并非所有退出都是可取消的，因此并非所有退出都会调用此函数。不要指望此函数能作为保存关键数据的地方，因为你会大失所望。应用在没有事先告知的情况下退出的方式有很多：可能断电、拔出电池、应用可能在任务管理器或命令行中被杀死，设备甚至可能发生意外的快速解体（也就是说，它可能会爆炸）。在所有这些情况下（可能还有其他情况），应用都不会收到即将退出的通知。
{@endtemplate}

{@tool sample}
此示例展示了应用如何取消（或不取消）操作系统发出的退出应用请求。目前仅在 macOS 和 Linux 上支持。

** See code in examples/api/lib/services/binding/handle_request_app_exit.0.dart **
{@end-tool}

另请参阅：

- [WidgetsBindingObserver.didRequestAppExit]，可重写以响应此消息。
- [WidgetsBinding.handleRequestAppExit]，它重写了此方法以通知其观察者。

### handleSystemMessage

```dart
Future<void> handleSystemMessage(Object systemMessage)
```

在 [SystemChannels.system] 消息通道上收到消息时调用的处理程序。

其他绑定可以重写此方法，以响应传入的系统消息。

### handleViewFocusChanged

```dart
void handleViewFocusChanged(ui.ViewFocusEvent event)
```

每当 [PlatformDispatcher] 收到某个视图的焦点状态已发生变化的通知时调用。

[event] 包含了改变了焦点状态的视图的视图 ID。

另请参阅：

- [PlatformDispatcher.onViewFocusChange]，它会调用此方法。

### initLicenses

```dart
void initLicenses()
```

将相关许可证添加到 [LicenseRegistry]。

默认情况下，[ServicesBinding] 的 [initLicenses] 实现会添加 `flutter` 工具在编译期间收集到的所有许可证。

### initializationComplete

```dart
Future<void> initializationComplete()
```

告知引擎绑定已完成注册。这会指示引擎在 Windows 上注册其顶层窗口处理程序。这标志着应用已能够处理来自引擎的“System.requestAppExit”信号。

### readInitialLifecycleStateFromNativeWindow

```dart
void readInitialLifecycleStateFromNativeWindow()
```

用 [dart:ui.PlatformDispatcher.initialLifecycleState] 初始化 [lifecycleState]。

一旦 [lifecycleState] 通过任何方式（包括此方法）被填充，此方法便不再执行任何操作。这是因为 [dart:ui.PlatformDispatcher.initialLifecycleState] 此时可能已经过时，再把 Dart VM 启动时的初始状态当作当前状态使用就没有意义了。

应通过订阅 [WidgetsBindingObserver.didChangeAppLifecycleState] 来获取最新状态。

### setSystemUiChangeCallback

```dart
void setSystemUiChangeCallback(SystemUiChangeCallback? callback)
```

为在 [SystemChannels.platform] 通道上收到的 `SystemChrome.systemUIChange` 方法调用设置回调。

通常不会直接调用此方法。此方法所响应的系统 UI 变化与 [SystemUiMode] 相关联，而后者通过 [SystemChrome] 配置。请使用 [SystemChrome.setSystemUIChangeCallback]，与其他 SystemChrome 设置一起配置。

另请参阅：

- [SystemChrome.setEnabledSystemUIMode]，用于指定应用运行时应显示哪种 [SystemUiMode]。
