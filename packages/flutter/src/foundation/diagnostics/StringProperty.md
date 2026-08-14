---
title: StringProperty
slug: StringProperty-class
---

将其字符串 [value] 用引号括起来的属性。

另请参阅：

- [MessageProperty]，更适合用于展示一条消息，而不是描述某个字符串值的属性。

## 构造函数

### new

```dart
StringProperty(
  String? name,
  T? value, {
  String? description,
  String? tooltip,
  bool showName,
  Object? defaultValue,
  bool quoted = true,
  String? ifEmpty,
  DiagnosticsTreeStyle? style,
  DiagnosticLevel level,
})
```

创建一个用于字符串的诊断属性。

## 实例属性

### quoted

该值是否用双引号括起来。
