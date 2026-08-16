---
title: RouteInformationReportingType
slug: RouteInformationReportingType-enum
---

[Router] 向 [RouteInformationProvider] 报告新的 [RouteInformation] 时所表达的意图。

另请参阅：

- [RouteInformationProvider.routerReportsNewRouteInformation]：当路由器（router）有新的路由信息要报告时，会调用此方法。

## 枚举值

### none

路由器（Router）没有特定的意图。

只要路由器检测到路由信息可能因重建而发生变化，就会生成新的路由信息。如果在重建期间既没有使用 [Router.neglect] 也没有使用 [Router.navigate]，这就是默认的类型。

### neglect

随附的 [RouteInformation] 是在一次 [Router.neglect] 调用期间生成的。

### navigate

随附的 [RouteInformation] 是在一次 [Router.navigate] 调用期间生成的。
