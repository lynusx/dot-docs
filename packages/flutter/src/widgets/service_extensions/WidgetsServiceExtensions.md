---
title: WidgetsServiceExtensions
slug: WidgetsServiceExtensions-enum
---

widgets 库的 service extension 常量。

这些常量会在框架中注册 service extension 时使用，也会被调用这些 service extension 的工具和服务使用。

这些扩展名各自对应的字符串值，应通过在枚举值上调用 `.name` 属性来获取。

## 枚举值

### debugDumpApp

一个 service extension 的名称，调用后会将该应用组件树的字符串表示形式输出到控制台。

另请参阅：

- [WidgetsBinding.initServiceExtensions]，该 service extension 就是在此处注册的。

### debugDumpFocusTree

一个 service extension 的名称，调用后会将焦点树（focus tree）的字符串表示形式输出到控制台。

另请参阅：

- [WidgetsBinding.initServiceExtensions]，该 service extension 就是在此处注册的。

### showPerformanceOverlay

一个 service extension 的名称，调用后会在该应用之上叠加显示一个性能图表。

另请参阅：

- [WidgetsApp.showPerformanceOverlayOverride]，即该 service extension 所暴露的标志位。
- [WidgetsBinding.initServiceExtensions]，该 service extension 就是在此处注册的。

### didSendFirstFrameEvent

一个 service extension 的名称，调用后会返回是否已在扩展流（Extension stream）上报告过第一个 'Flutter.Frame' 事件。

另请参阅：

- [WidgetsBinding.initServiceExtensions]，该 service extension 就是在此处注册的。

### didSendFirstFrameRasterizedEvent

一个 service extension 的名称，调用后会返回第一帧是否已完成光栅化，以及是否已发送 'Rasterized first useful frame' 跟踪事件。

另请参阅：

- [WidgetsBinding.initServiceExtensions]，该 service extension 就是在此处注册的。

### fastReassemble

一个 service extension 的名称，调用后会重新组装（reassemble）该应用。

另请参阅：

- [WidgetsBinding.initServiceExtensions]，该 service extension 就是在此处注册的。

### profileWidgetBuilds

一个 service extension 的名称，调用后会改变 [debugProfileBuildsEnabled] 的值，从而为每个被构建的组件添加 [Timeline] 事件。

另请参阅：

- [debugProfileBuildsEnabled]，即该 service extension 所暴露的标志位。
- [WidgetsBinding.initServiceExtensions]，该 service extension 就是在此处注册的。

### profileUserWidgetBuilds

一个 service extension 的名称，调用后会改变 [debugProfileBuildsEnabledUserWidgets] 的值，从而为每个由用户创建、且被构建的组件添加 [Timeline] 事件。

另请参阅：

- [debugProfileBuildsEnabledUserWidgets]，即该 service extension 所暴露的标志位。
- [WidgetsBinding.initServiceExtensions]，该 service extension 就是在此处注册的。

### debugAllowBanner

一个 service extension 的名称，调用后会改变 [WidgetsApp.debugAllowBannerOverride] 的值，用于控制调试模式应用中调试横幅（debug banner）的可见性。

另请参阅：

- [WidgetsApp.debugAllowBannerOverride]，即该 service extension 所暴露的标志位。
- [WidgetsBinding.initServiceExtensions]，该 service extension 就是在此处注册的。

### accessibilityEvaluations

一个 service extension 的名称，调用后会对组件树执行无障碍评估，并返回评估结果。

另请参阅：

- [WidgetsBinding.initServiceExtensions]，该 service extension 就是在此处注册的。
