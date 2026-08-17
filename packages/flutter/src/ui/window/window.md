---
title: window
slug: window-variable
---

已弃用，将在未来版本的 Flutter 中移除。

弃用此全局属性，是为了给 Flutter 即将支持的多视图和多窗口功能做准备。

对于只有一个 view 的应用（例如为单屏移动设备设计的应用），此属性代表主视图。如果嵌入层支持多个 view，它会指向创建的第一个 view（假定为主视图）。如果尚未创建任何 view，或第一个 view 已被移除，此属性会抛出异常。

对于依赖访问此已弃用属性的代码，可通过以下方式迁移：

如果有可用的 [BuildContext]，可考虑通过 [View.of] 查找与该 context 关联的当前 [FlutterView]，它能提供与此已弃用属性相同的功能。不过，特定平台的功能已迁移到 [PlatformDispatcher] 中，可以通过 [View.of] 返回的 view 上的 [FlutterView.platformDispatcher] 来访问。使用带 [BuildContext] 的 [View.of]，是迁移出此已弃用 [window] 属性的首选方式。

如果没有可用的 context 来查找 [FlutterView]，可以直接使用 [PlatformDispatcher] 来获取特定平台的功能。它还在 [PlatformDispatcher.views] 中维护了一份所有可用 [FlutterView] 的列表，可以在没有 context 的情况下访问特定 view 的功能。如果可能，应优先通过绑定（例如 `WidgetsBinding.instance.platformDispatcher`）访问 [PlatformDispatcher]，而不是使用静态单例 [PlatformDispatcher.instance]。关于为何推荐这种做法，参阅 [PlatformDispatcher.instance]。

另请参阅：

- [FlutterView]，使应用能够访问特定 view 的功能。
- [PlatformDispatcher]，使应用能够访问特定平台的功能。
- [PlatformDispatcher.views]，所有可用 view 的列表。
