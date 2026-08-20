---
title: NetworkInterface
slug: NetworkInterface-class
---

[NetworkInterface] 表示当前系统上一个活动的网络接口。它包含绑定到该接口的一系列 [InterfaceAddress]。

## 静态属性

### listSupported

无设置器（setter）
是否支持 [list] 方法。

[list] 方法在 Dart 支持的所有平台上都可用，因此此属性始终为 true。

## 静态方法

### list

```dart
Future<List<NetworkInterface>> list({
  bool includeLoopback = false,
  bool includeLinkLocal = false,
  InternetAddressType type = InternetAddressType.any,
})
```

查询系统中的 [NetworkInterface]。

如果 [includeLoopback] 为 `true`，返回的列表将包含环回设备（loopback device）。默认值为 `false`。

如果 [includeLinkLocal] 为 `true`，返回的 [NetworkInterface] 的地址列表可能包含链路本地地址（link local address）。默认值为 `false`。

如果 [type] 为 [InternetAddressType.IPv4] 或 [InternetAddressType.IPv6]，则只会查找指定类型的地址。默认值为 [InternetAddressType.any]。

## 实例属性

### addresses

无设置器（setter）
当前绑定到此 [NetworkInterface] 的 [InterfaceAddress] 列表。

### index

无设置器（setter）
此 [NetworkInterface] 的索引。

### name

无设置器（setter）
此 [NetworkInterface] 的名称。
