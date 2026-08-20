---
title: latin1
slug: latin1-variable
---

[Latin1Codec] 默认实现的一个实例。

此实例便于访问最常见的 ISO Latin 1 使用场景。

示例：

```dart
var encoded = latin1.encode("blåbærgrød");
var decoded = latin1.decode([0x62, 0x6c, 0xe5, 0x62, 0xe6,
                             0x72, 0x67, 0x72, 0xf8, 0x64]);
```
