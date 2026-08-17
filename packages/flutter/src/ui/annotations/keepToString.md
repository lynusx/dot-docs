---
title: keepToString
slug: keepToString-variable
---

该注解用于保留 [Object.toString] 的重写实现，不将其移除以做体积优化。

对于特定的 uri（目前是 `dart:ui` 和 `package:flutter`），Dart 编译器会在 profile/release 模式下移除类中 [Object.toString] 的重写实现，以减小代码体积。

各个类可以通过以下注解选择退出这一行为：

- `@pragma('flutter:keep-to-string')`
- `@pragma('flutter:keep-to-string-in-subtypes')`

参阅 https://github.com/dart-lang/sdk/blob/main/runtime/docs/pragmas.md

例如，在下面这个类中，即使 `--delete-tostring-package-uri` 选项本应生效并把 `toString` 方法替换为 `return super.toString()`，它仍会保持为 `return _buffer.toString();`。（按照惯例，`dart:ui` 通常以 `as ui` 的方式导入，因此这里带有该前缀。）

```dart
class MyStringBuffer {
  final StringBuffer _buffer = StringBuffer();

  // ...

  @ui.keepToString
  @override
  String toString() {
    return _buffer.toString();
  }
}
```
