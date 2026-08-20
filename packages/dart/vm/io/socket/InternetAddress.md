---
title: InternetAddress
slug: InternetAddress-class
---

互联网地址或 Unix 域地址。

此对象保存一个互联网地址。如果此互联网地址是 DNS 查询的结果，该地址还会保存进行查询所用的主机名。互联网地址与端口号结合，表示一个套接字可以连接或监听套接字可以绑定的端点。

## 构造函数

### new

```dart
InternetAddress(String address, {InternetAddressType? type})
```

根据数字地址或文件路径创建一个新的 [InternetAddress]。

如果 [type] 为 [InternetAddressType.IPv4]，[address] 必须是数字形式的 IPv4 地址（点分十进制表示法）。如果 [type] 为 [InternetAddressType.IPv6]，[address] 必须是数字形式的 IPv6 地址（十六进制表示法）。如果 [type] 为 [InternetAddressType.unix]，[address] 必须是有效的文件路径。如果省略 [type]，[address] 必须是数字形式的 IPv4 或 IPv6 地址，类型会根据格式自动推断。

### fromRawAddress

```dart
InternetAddress.fromRawAddress(
  Uint8List rawAddress, {
  InternetAddressType? type,
})
```

根据提供的原始地址字节创建一个新的 [InternetAddress]。

如果 [type] 为 [InternetAddressType.IPv4]，[rawAddress] 的长度必须为 4。如果 [type] 为 [InternetAddressType.IPv6]，[rawAddress] 的长度必须为 16。如果 [type] 为 [InternetAddressType.unix]，[rawAddress] 必须是有效的 UTF-8 编码文件路径。

如果省略 [type]，[rawAddress] 的长度必须为 4 或 16，此时类型会分别默认为 [InternetAddressType.IPv4] 或 [InternetAddressType.IPv6]。

## 静态属性

### anyIPv4

no setter
IP 版本 4 的任意地址。

在使用 IP 版本 4（IPv4）监听所有网卡地址时，使用此地址。

### anyIPv6

no setter
IP 版本 6 的任意地址。

在使用 IP 版本 6（IPv6）监听所有网卡地址时，使用此地址。

### loopbackIPv4

no setter
IP 版本 4 的回环地址。

在使用 IP 版本 4（IPv4）监听或连接回环网卡时，使用此地址。

### loopbackIPv6

no setter
IP 版本 6 的回环地址。

在使用 IP 版本 6（IPv6）监听或连接回环网卡时，使用此地址。

## 静态方法

### lookup

```dart
Future<List<InternetAddress>> lookup(
  String host, {
  InternetAddressType type = InternetAddressType.any,
})
```

查询一个主机的地址。

如果 [type] 为 [InternetAddressType.any]，会同时查询 IP 版本 4（IPv4）和 IP 版本 6（IPv6）地址。如果 [type] 为 [InternetAddressType.IPv4] 或 [InternetAddressType.IPv6]，则只会查询指定类型的地址。返回列表的顺序可能会随时间变化，且很可能会变化。

### tryParse

```dart
InternetAddress? tryParse(String address)
```

尝试将 [address] 解析为数字地址。

如果 [address] 不是数字形式的 IPv4（点分十进制表示法）或 IPv6（十六进制表示法）地址，则返回 `null`。

## 实例属性

### address

no setter
主机的数字地址。

对于 IPv4 地址，使用点分十进制表示法；对于 IPv6 地址，使用十六进制表示法；对于 Unix 域地址，则是一个文件路径。

### host

no setter
用于查询该地址所使用的主机名。

如果该地址没有关联的主机名，则返回 [address]。

### isLinkLocal

no setter
[InternetAddress] 的作用域是否为链路本地。

### isLoopback

no setter
[InternetAddress] 是否为回环地址。

### isMulticast

no setter
[InternetAddress] 的作用域是否为组播。

### rawAddress

no setter
此 [InternetAddress] 的原始地址。

对于 IP 地址，结果是长度为 4 或 16 字节的列表。对于 Unix 域地址，返回表示 [address] 的 UTF-8 编码字节序列。

返回的列表是一份新的副本，因此可以修改该列表而不影响 [InternetAddress] 本身。

### type

no setter
此 [InternetAddress] 的地址族。

## 实例方法

### reverse

```dart
Future<InternetAddress> reverse()
```

对此 [address] 执行反向 DNS 查询。

返回一个新的 [InternetAddress]，其地址相同，但 [host] 字段会被设置为查询结果。

如果此地址是 Unix 域地址，则不执行查询，直接返回此地址本身。
