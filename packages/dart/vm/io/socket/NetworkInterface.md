---
title: NetworkInterface
slug: NetworkInterface-class
---

A [NetworkInterface] represents an active network interface on the current system. It contains a list of [InterfaceAddress]es that are bound to the interface.

## 静态属性

### listSupported

no setter
Whether the [list] method is supported.

The [list] method is supported on all platforms supported by Dart so this property is always true.

## 静态方法

### list

```dart
Future<List<NetworkInterface>> list({
  bool includeLoopback = false,
  bool includeLinkLocal = false,
  InternetAddressType type = InternetAddressType.any,
})
```

Query the system for [NetworkInterface]s.

If [includeLoopback] is `true`, the returned list will include the loopback device. Default is `false`.

If [includeLinkLocal] is `true`, the list of addresses of the returned [NetworkInterface]s, may include link local addresses. Default is `false`.

If [type] is either [InternetAddressType.IPv4] or [InternetAddressType.IPv6] it will only lookup addresses of the specified type. Default is [InternetAddressType.any].

## 实例属性

### addresses

no setter
The list of [InterfaceAddress]es currently bound to this [NetworkInterface].

### index

no setter
The index of the [NetworkInterface].

### name

no setter
The name of the [NetworkInterface].
