---
title: AppExitType
slug: AppExitType-enum
---

调用 [ServicesBinding.exitApplication] 时要执行的应用退出类型。

## 枚举值

### cancelable

请求应用开始有序退出，通过 [WidgetsBinding] 向框架发回一个请求。如果框架以 [AppExitResponse.exit] 响应，则会按与 [required] 退出相同的步骤继续；如果以 [AppExitResponse.cancel] 响应，则退出请求会被取消，应用继续正常运行。

### required

一个不可取消的有序退出请求。引擎会关闭自身并调用原生 UI 工具包的退出 API。

如果需要更快、也更危险的退出方式，可以直接调用 `dart:io` 的 `exit()`，此时连原生工具包的退出 API 都不会被调用。这种方式相当危险，因为引擎可能因未被正确关闭而崩溃，导致应用在退出时崩溃。
