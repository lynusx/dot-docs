---
title: FoundationServiceExtensions
slug: FoundationServiceExtensions-enum
---

foundation 库的服务扩展常量。

这些常量将在框架中注册服务扩展时使用，同时也会被调用这些服务扩展的工具和服务使用。

每个扩展名的字符串值应通过在对应枚举值上调用 `.name` 属性获取。

## 枚举值

### reassemble

服务扩展的名称，调用后会使整个应用重新绘制。

另请参阅：

- [BindingBase.initServiceExtensions]，该服务扩展的注册位置。

### exit

服务扩展的名称，调用后会终止 Flutter 应用。

另请参阅：

- [BindingBase.initServiceExtensions]，该服务扩展的注册位置。

### connectedVmServiceUri

服务扩展的名称，调用后可获取或设置 [connectedVmServiceUri] 的值。

另请参阅：

- [connectedVmServiceUri]，用于存储已连接的 vm service 协议的 URI。
- [BindingBase.initServiceExtensions]，该服务扩展的注册位置。

### activeDevToolsServerAddress

服务扩展的名称，调用后可获取或设置 [activeDevToolsServerAddress] 的值。

另请参阅：

- [activeDevToolsServerAddress]，用于存储调试此应用所用的活动 DevTools 服务器地址。
- [BindingBase.initServiceExtensions]，该服务扩展的注册位置。

### platformOverride

服务扩展的名称，调用后会更改 [defaultTargetPlatform] 的值，从而控制框架针对哪种 [TargetPlatform] 执行。

另请参阅：

- [debugDefaultTargetPlatformOverride]，此服务扩展所暴露的标志位。
- [BindingBase.initServiceExtensions]，该服务扩展的注册位置。

### brightnessOverride

服务扩展的名称，调用后会覆盖平台的 [Brightness]。

另请参阅：

- [debugBrightnessOverride]，此服务扩展所暴露的标志位。
- [BindingBase.initServiceExtensions]，该服务扩展的注册位置。
