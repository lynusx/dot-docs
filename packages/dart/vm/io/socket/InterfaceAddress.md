---
title: InterfaceAddress
slug: InterfaceAddress-class
---

一个绑定到 [NetworkInterface] 的 [InternetAddress]，并附带了网络配置详情。

除地址本身外，还提供前缀长度（也称子网掩码长度），以及对 IPv4 地址而言的该网络的广播地址。

## 实例属性

### broadcast

无设置方法
此网络的广播地址。

只有 IPv4 网络才有广播地址，对于 IPv6 地址，返回 `null`。

### prefixLength

无设置方法
该网络的前缀长度，也称子网掩码长度。

例如，在 IPv4 中前缀长度 `24` 对应子网掩码 `255.255.255.0`；在 IPv6 中，前缀长度 `64` 表示地址的前 64 位是网络前缀。
