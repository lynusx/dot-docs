---
title: RouteInformation
slug: RouteInformation-class
---

一条路由信息。

路由信息由应用的一个位置字符串（location）和一个用于在该位置配置应用的状态对象组成。

这些信息以两种方向流动：从 [RouteInformationProvider] 流向 [Router]，或从 [Router] 流向 [RouteInformationProvider]。

在前一种情形中，[RouteInformationProvider] 会在有新的 [RouteInformation] 可用时通知 [Router] 组件，[Router] 组件获取这些信息后据此进行导航。

后一种情形发生在 Web 应用中，此时 [Router] 会把路由变化报告回 Web 引擎。

应用当前的 [RouteInformation] 也用于状态恢复。在应用被终止之前，[Router] 会借助 [RouteInformationProvider] 把自己当前的配置转换为一个 [RouteInformation] 对象，该对象随后被序列化并持久化保存。在状态恢复期间，该对象会被反序列化并传回 [RouteInformationProvider]，后者再将其转换为 [Router] 的配置，供其据此恢复状态。

## 构造函数

### new

```dart
const RouteInformation({
  @Deprecated(
    'Pass Uri.parse(location) to uri parameter instead. '
    'This feature was deprecated after v3.8.0-3.0.pre.',
  )
  String? location,
  Uri? uri,
  Object? state,
})
```

创建一个路由信息对象。

`location` 和 `uri` 二者中必须至少有一个不为 null。

## 实例属性

### location

无 setter
应用的位置。

该字符串通常是由多个字符串标识符以斜杠分隔而组成的，例如：`/`、`/path`、`/path/to/the/app`。

### state

应用在 [uri] 处的状态。

即便处于同一位置，应用也可能有不同的状态。例如 [TextField] 中的文本，或 [ScrollView] 的滚动位置。这些组件状态都可以存放在 [state] 中。

在 Web 平台上，当 [Router] 通过 [PlatformRouteInformationProvider] 把此路由信息报告回 Web 引擎时，该信息会被存储在浏览器历史记录中。当用户点击前进或后退按钮时，该信息会随 [uri] 一起被传回。

出于状态恢复的目的，此信息也会与 [uri] 一起被序列化并持久化保存。在状态恢复期间，此信息会重新提供给 [Router]，使其能够将配置恢复到之前的状态。

该状态必须是可序列化的。

### uri

无 setter
应用的 uri 位置。

如果此对象是由深层链接（deep link）请求创建的，host 和 scheme 就不会为空，它们代表重定向此深层链接的网站。

在 Web 平台上，host 和 scheme 始终为空。
