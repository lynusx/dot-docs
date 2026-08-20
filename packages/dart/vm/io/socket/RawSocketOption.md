---
title: RawSocketOption
slug: RawSocketOption-class
---

[RawSocketOption] 作为参数传给 [Socket.setRawOption] 和 [RawSocket.setRawOption]，用于自定义底层套接字的行为。

它允许对套接字选项进行细粒度控制，其值会传递给底层平台的 setsockopt 和 getsockopt 实现。

## 构造函数

### new

```dart
const RawSocketOption(int level, int option, Uint8List value)
```

为 [RawSocket.getRawOption] 和 [RawSocket.setRawOption] 创建一个 [RawSocketOption]。

[level] 和 [option] 参数分别对应 `getsockopt()` 和 `setsockopt()` 原生调用中的 `level` 和 `optname` 参数。

value 参数及其长度对应原生调用中的 optval 和 length 参数。

对于 [RawSocket.getRawOption] 调用，调用成功后 value 参数会被更新（但其长度不会改变）。

对于 [RawSocket.setRawOption] 调用，value 参数会被用来设置该选项。

### fromBool

```dart
RawSocketOption.fromBool(int level, int option, bool value)
```

便捷构造函数，用于创建基于布尔值的 [RawSocketOption]。

### fromInt

```dart
RawSocketOption.fromInt(int level, int option, int value)
```

便捷构造函数，用于创建基于整数的 [RawSocketOption]。

## 静态属性

### IPv4MulticastInterface

no setter
`IP_MULTICAST_IF` 的套接字选项。

### IPv6MulticastInterface

no setter
`IPV6_MULTICAST_IF` 的套接字选项。

### levelIPv4

no setter
`IPPROTO_IP` 的套接字层级选项。

### levelIPv6

no setter
`IPPROTO_IPV6` 的套接字层级选项。

### levelSocket

no setter
`SOL_SOCKET` 的套接字层级选项。

### levelTcp

no setter
`IPPROTO_TCP` 的套接字层级选项。

### levelUdp

no setter
`IPPROTO_UDP` 的套接字层级选项。

## 实例属性

### level

要设置或获取的选项所在的层级。

另请参阅：

- [RawSocketOption.levelSocket]
- [RawSocketOption.levelIPv4]
- [RawSocketOption.levelIPv6]
- [RawSocketOption.levelTcp]
- [RawSocketOption.levelUdp]

### option

要设置或获取的选项的数值 ID。

### value

要设置的原始数据，或用于写入当前选项值的数组。

此列表的长度必须与预期选项相符。对于大多数接受 [int] 或 [bool] 值的选项，长度应为 4。对于期望结构体（如 in_addr_t）的选项，长度应为该结构体的正确长度。
