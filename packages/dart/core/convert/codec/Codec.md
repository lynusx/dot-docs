---
title: Codec
slug: Codec-class
---

[Codec] 用于编码数据，并在支持的情况下解码数据。

编解码器（Codec）可以进行融合。例如，融合 [json] 和 [utf8] 会产生一个编码器，它既可以将 JSON 对象直接转换为字节，也可以将字节直接解码为 JSON 对象。

融合后的编解码器通常会尝试优化操作，其速度可能比分步单独执行每个编码步骤更快。

[Codec] 类为 [encode]、[decode]、[fuse] 和 [inverted] 提供了默认实现。子类可以选择为它们提供更高效的实现。

## 实例属性

### decoder

无 setter
返回 `this` 的解码器，用于将 [T] 转换为 [S]。

它可能是有状态的，不应重复使用。

### encoder

无 setter
返回从 [S] 到 [T] 的编码器。

它可能是有状态的，不应重复使用。

### inverted

无 setter
对 `this` 进行反转。

生成的编解码器中 [encoder] 与 [decoder] 互换。

## 实例方法

### decode

```dart
S decode(T encoded)
```

解码 [encoded] 数据。

输入会按照 `decoder.convert` 的方式进行解码。

### encode

```dart
T encode(S input)
```

编码 [input]。

输入会按照 `encoder.convert` 的方式进行编码。

### fuse

```dart
Codec<S, R> fuse(Codec<T, R> other)
```

将 `this` 与 `other` 融合。

编码时，融合后的编解码器会先用 `this` 编码，再用 [other] 编码。

解码时，融合后的编解码器会先用 [other] 解码，再用 `this` 解码。

在某些情况下，需要使用 [inverted] 编解码器才能正确地进行融合。也就是说，`this` 的输出类型（[T]）必须与第二个编解码器 [other] 的输入类型相匹配。

示例：

```dart
final jsonToBytes = json.fuse(utf8);
List<int> bytes = jsonToBytes.encode(["json-object"]);
var decoded = jsonToBytes.decode(bytes);
assert(decoded is List && decoded[0] == "json-object");

var inverted = json.inverted;
var jsonIdentity = json.fuse(inverted);
var jsonObject = jsonIdentity.encode(["1", 2]);
assert(jsonObject is List && jsonObject[0] == "1" && jsonObject[1] == 2);
```
