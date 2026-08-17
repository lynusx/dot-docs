---
title: AppExitResponse
slug: AppExitResponse-enum
---

对应用退出请求可能做出的响应。

通常通过创建一个 [AppLifecycleListener] 并提供 [AppLifecycleListener.onExitRequested] 回调，或重写 [WidgetsBindingObserver.didRequestAppExit] 来响应此请求。

## 枚举值

### exit

可以继续退出应用。

### cancel

取消退出：不要退出应用。
