---
title: AppLifecycleState
slug: AppLifecycleState-enum
---

应用运行期间可能处于的各种状态。

某些平台不支持的状态，会在受支持的状态之间转换时由框架合成出来，从而让所有实现共用同一个状态机。

初始状态值为 [detached]，一旦从平台收到首次生命周期更新，就会更新为当前状态（通常是 [resumed]）。

出于历史原因和命名冲突，Flutter 的应用状态名称并不与所有平台上的状态名称一一对应。例如在 Android 上，当操作系统调用 [`Activity.onPause`](<https://developer.android.com/reference/android/app/Activity#onPause()>) 时，Flutter 会进入 [inactive] 状态；而当 Android 调用 [`Activity.onStop`](<https://developer.android.com/reference/android/app/Activity#onStop()>) 时，Flutter 会进入 [paused] 状态。各状态在每个平台上的具体含义参阅其各自的文档说明。

可以从 [SchedulerBinding.instance.lifecycleState] 获取当前应用状态，并可通过创建一个 [AppLifecycleListener]，或通过重写 [WidgetsBindingObserver] 的 [WidgetsBindingObserver.didChangeAppLifecycleState] 方法来观察状态的变化。

应用不应假定自己总能收到所有可能的通知。

例如，如果应用被任务管理器杀死、收到 kill 信号、用户拔掉了设备电源，或设备发生了突发性物理拆解，应用突然终止之前不会发送任何通知，某些状态也可能被跳过。

另请参阅：

- [AppLifecycleListener]，一个用于观察生命周期状态的对象，提供状态转换回调。
- [WidgetsBindingObserver]，用于从组件层观察生命周期状态的一种机制。
- iOS 的 [UIKit 活动生命周期](https://developer.apple.com/documentation/uikit/app_and_environment/managing_your_app_s_life_cycle?language=objc)文档。
- Android 的[活动生命周期](https://developer.android.com/guide/components/activities/activity-lifecycle)文档。
- macOS 的 [AppKit 活动生命周期](https://developer.apple.com/documentation/appkit/nsapplicationdelegate?language=objc)文档。

## 枚举值

### detached

应用仍由某个 Flutter 引擎托管，但与任何宿主视图都处于分离状态。

应用在初始化之前默认处于此状态；在所有视图都已分离之后（适用于 Android、iOS 和 Web），也可能处于此状态。

应用处于此状态时，引擎在没有视图的情况下运行。

此状态只会在 iOS、Android 和 Web 上进入，尽管在所有平台上，这都是应用开始运行之前的默认状态。

### resumed

在所有平台上，此状态都表示应用处于正在运行、具有输入焦点且可见的默认运行模式。

在 Android 上，此状态对应于 Flutter 宿主视图在 Android 处于"resumed"状态时获得焦点（[`Activity.onWindowFocusChanged`](<https://developer.android.com/reference/android/app/Activity#onWindowFocusChanged(boolean)>) 以 `true` 被调用）。如果应用失去了焦点（[`Activity.onWindowFocusChanged`](<https://developer.android.com/reference/android/app/Activity#onWindowFocusChanged(boolean)>) 以 `false` 被调用），但尚未调用 [`Activity.onPause`](<https://developer.android.com/reference/android/app/Activity#onPause()>)，Flutter 应用有可能处于 [inactive] 状态，同时仍处于 Android 的 ["onResume"](https://developer.android.com/guide/components/activities/activity-lifecycle) 状态。

在 iOS 和 macOS 上，此状态对应于应用在前台以活动状态运行。

### inactive

应用至少有一个视图可见，但没有任何视图具有输入焦点。除此之外应用正常运行。

在非 Web 的桌面平台上，此状态对应于应用不在前台、但仍有可见窗口。

在 Web 上，此状态对应于应用运行在没有输入焦点的窗口或标签页中。

在 iOS 和 macOS 上，此状态对应于 Flutter 宿主视图在前台以非活动状态运行。当应用处于通话中、正在响应 TouchID 请求、进入应用切换器或控制中心，或托管 Flutter 应用的 UIViewController 正在转换时，应用会转入此状态。

在 Android 上，此状态对应于 Flutter 宿主视图处于 Android 的暂停状态（即已调用 [`Activity.onPause`](<https://developer.android.com/reference/android/app/Activity#onPause()>)），或处于 Android 的"resumed"状态（即已调用 [`Activity.onResume`](<https://developer.android.com/reference/android/app/Activity#onResume()>)）但没有窗口焦点。应用转入此状态的例子包括：应用被部分遮挡或另一个 activity 获得了焦点、应用在分屏中运行但不是当前应用、应用被电话打断、画中画应用、系统对话框、另一个视图。当通知栏下拉，或应用切换器可见时，应用也会处于非活动状态。

在 Android 和 iOS 上，处于此状态的应用应假定自己随时可能变为 [hidden] 和 [paused]。

### hidden

应用的所有视图都被隐藏，原因可能是应用即将被暂停（在 iOS 和 Android 上），或应用已被最小化，或被放置到一个不再可见的桌面（在非 Web 桌面平台上），或运行在一个不再可见的窗口或标签页中（在 Web 上）。

在 iOS 和 Android 上，为了让状态机在所有平台上保持一致，从 [inactive] 进入 [paused] 之前，以及从 [paused] 进入 [inactive] 之前，都会合成一次到此状态的转换。这样一来，想要知道应用何时在概念上"被隐藏"的跨平台实现，只需编写一个处理程序即可。

### paused

应用当前对用户不可见，且不响应用户输入。

应用处于此状态时，引擎不会调用 [PlatformDispatcher.onBeginFrame] 和 [PlatformDispatcher.onDrawFrame] 回调。

此状态只会在 iOS 和 Android 上进入。
