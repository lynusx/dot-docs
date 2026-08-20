---
title: utf8
slug: utf8-variable
---

[Utf8Codec] 默认实现的一个实例。

此实例便于访问最常见的 UTF-8 使用场景。

示例：

```dart
var encoded = utf8.encode("Îñţérñåţîöñåļîžåţîờñ");
var decoded = utf8.decode([0x62, 0x6c, 0xc3, 0xa5, 0x62, 0xc3, 0xa6,
                           0x72, 0x67, 0x72, 0xc3, 0xb8, 0x64]);
```
