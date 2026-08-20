---
title: ascii
slug: ascii-variable
---

[AsciiCodec] 默认实现的一个实例。

此实例便于访问最常见的 ASCII 使用场景。

示例：

```dart
var encoded = ascii.encode("This is ASCII!");
var decoded = ascii.decode([0x54, 0x68, 0x69, 0x73, 0x20, 0x69, 0x73,
                            0x20, 0x41, 0x53, 0x43, 0x49, 0x49, 0x21]);
```
