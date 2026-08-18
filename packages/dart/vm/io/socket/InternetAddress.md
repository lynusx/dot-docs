---
title: InternetAddress
slug: InternetAddress-class
---

An internet address or a Unix domain address.

This object holds an internet address. If this internet address is the result of a DNS lookup, the address also holds the hostname used to make the lookup. An Internet address combined with a port number represents an endpoint to which a socket can connect or a listening socket can bind.

## 构造函数

### new

```dart
InternetAddress(String address, {InternetAddressType? type})
```

Creates a new [InternetAddress] from a numeric address or a file path.

If [type] is [InternetAddressType.IPv4], [address] must be a numeric IPv4 address (dotted-decimal notation). If [type] is [InternetAddressType.IPv6], [address] must be a numeric IPv6 address (hexadecimal notation). If [type] is [InternetAddressType.unix], [address] must be a valid file path. If [type] is omitted, [address] must be either a numeric IPv4 or IPv6 address and the type is inferred from the format.

### fromRawAddress

```dart
InternetAddress.fromRawAddress(
  Uint8List rawAddress, {
  InternetAddressType? type,
})
```

Creates a new [InternetAddress] from the provided raw address bytes.

If the [type] is [InternetAddressType.IPv4], the [rawAddress] must have length 4. If the [type] is [InternetAddressType.IPv6], the [rawAddress] must have length 16. If the [type] is [InternetAddressType.unix], the [rawAddress] must be a valid UTF-8 encoded file path.

If [type] is omitted, the [rawAddress] must have a length of either 4 or 16, in which case the type defaults to [InternetAddressType.IPv4] or [InternetAddressType.IPv6] respectively.

## 静态属性

### anyIPv4

no setter
IP version 4 any address.

Use this address when listening on the addresses of all adapters using IP version 4 (IPv4).

### anyIPv6

no setter
IP version 6 any address.

Use this address when listening on the addresses of all adapters using IP version 6 (IPv6).

### loopbackIPv4

no setter
IP version 4 loopback address.

Use this address when listening on or connecting to the loopback adapter using IP version 4 (IPv4).

### loopbackIPv6

no setter
IP version 6 loopback address.

Use this address when listening on or connecting to the loopback adapter using IP version 6 (IPv6).

## 静态方法

### lookup

```dart
Future<List<InternetAddress>> lookup(
  String host, {
  InternetAddressType type = InternetAddressType.any,
})
```

Looks up the addresses of a host.

If [type] is [InternetAddressType.any], it will lookup both IP version 4 (IPv4) and IP version 6 (IPv6) addresses. If [type] is either [InternetAddressType.IPv4] or [InternetAddressType.IPv6] it will only lookup addresses of the specified type. The order of the list can, and most likely will, change over time.

### tryParse

```dart
InternetAddress? tryParse(String address)
```

Attempts to parse [address] as a numeric address.

Returns `null` If [address] is not a numeric IPv4 (dotted-decimal notation) or IPv6 (hexadecimal representation) address.

## 实例属性

### address

no setter
The numeric address of the host.

For IPv4 addresses this is using the dotted-decimal notation. For IPv6 it is using the hexadecimal representation. For Unix domain addresses, this is a file path.

### host

no setter
The host used to lookup the address.

If there is no host associated with the address this returns the [address].

### isLinkLocal

no setter
Whether the scope of the [InternetAddress] is a link-local.

### isLoopback

no setter
Whether the [InternetAddress] is a loopback address.

### isMulticast

no setter
Whether the scope of the [InternetAddress] is multicast.

### rawAddress

no setter
The raw address of this [InternetAddress].

For an IP address, the result is either a 4 or 16 byte long list. For a Unix domain address, UTF-8 encoded byte sequences that represents [address] is returned.

The returned list is a fresh copy, making it possible to change the list without modifying the [InternetAddress].

### type

no setter
The address family of the [InternetAddress].

## 实例方法

### reverse

```dart
Future<InternetAddress> reverse()
```

Performs a reverse DNS lookup on this [address]

Returns a new [InternetAddress] with the same address, but where the [host] field set to the result of the lookup.

If this address is Unix domain addresses, no lookup is performed and this address is returned directly.
