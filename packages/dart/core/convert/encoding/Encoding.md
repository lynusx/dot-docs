---
title: Encoding
slug: Encoding-class
---

一个开放式的编码集合。

编码（encoding）是一种 [Codec]，用于将字符串编码为字节列表。

此类为 [decodeStream] 提供了默认实现，该实现不是增量式的：它会先收集全部输入，再进行解码。子类可以选择使用此默认实现，也可以实现效率更高的流式解码。

## 静态方法

### getByName

```dart
Encoding? getByName(String? name)
```

返回指定名称字符集对应的 [Encoding]。

所使用的名称是该字符集的 IANA 官方名称（参见 [IANA character sets][]），名称不区分大小写。

[IANA character sets]: http://www.iana.org/assignments/character-sets/character-sets.xml

如果不支持该字符集，则返回 `null`。

## 实例属性

### decoder

无 setter
返回 `this` 的解码器，用于将 `List<int>` 转换为 `String`。

它可能是有状态的，不应重复使用。

### encoder

无 setter
返回从 `String` 到 `List<int>` 的编码器。

它可能是有状态的，不应重复使用。

### name

无 setter
该编码的名称。

如果该编码是标准化编码，则此名称是该字符集某个 IANA 官方名称的小写形式（参见 http://www.iana.org/assignments/character-sets/character-sets.xml）
