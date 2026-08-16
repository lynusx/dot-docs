---
title: RoutePopDisposition
slug: RoutePopDisposition-enum
---

表示当前路由是否应该出栈（pop）。

作为 [Route.willPop] 的返回值使用。

另请参阅：

- [WillPopScope]，一个接入路由 [Route.willPop] 机制的组件。

## 枚举值

### pop

出栈该路由。

如果 [Route.willPop] 或 [Route.popDisposition] 返回 [pop]，返回键就会真正让当前路由出栈。

### doNotPop

不出栈该路由。

如果 [Route.willPop] 或 [Route.popDisposition] 返回 [doNotPop]，返回键会被忽略。

### bubble

将此事件委托给下一级导航处理。

如果 [Route.willPop] 或 [Route.popDisposition] 返回 [bubble]，返回键会交由 [SystemNavigator] 处理，这通常会关闭应用。
