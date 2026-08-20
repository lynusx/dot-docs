---
title: json
slug: json-variable
---

[JsonCodec] 默认实现的一个实例。

此实例便于访问最常见的 JSON 使用场景。

示例：

```dart
var encoded = json.encode([1, 2, { "a": null }]);
var decoded = json.decode('["foo", { "bar": 499 }]');
```

如果局部变量遮蔽了 [json] 常量，可以改用顶层函数 [jsonEncode] 和 [jsonDecode]。
