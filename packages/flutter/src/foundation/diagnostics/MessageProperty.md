---
title: MessageProperty
slug: MessageProperty-class
---

以属性形式显示的调试消息。

{@tool snippet}

下面这两个属性更适合用 [MessageProperty] 类而非 [StringProperty] 来表达，因为其意图是以属性样式展示一条消息，而不是描述对象某个实际属性的值：

```dart
MessageProperty table = MessageProperty('table size', '$columns\u00D7$rows');
MessageProperty usefulness = MessageProperty('usefulness ratio', 'no metrics collected yet (never painted)');
```

{@end-tool}
{@tool snippet}

而当属性拥有一个具体的字符串值时，[StringProperty] 则更为合适：

```dart
StringProperty name = StringProperty('name', _name);
```

{@end-tool}

另请参阅：

- [DiagnosticsNode.message]，为没有明确属性名的消息提供相同的作用。
- [StringProperty]，更适合用于值为字符串的属性。

## 构造函数

### new

```dart
MessageProperty(
  String name,
  String message, {
  DiagnosticsTreeStyle? style = DiagnosticsTreeStyle.singleLine,
  DiagnosticLevel level = DiagnosticLevel.info,
})
```

创建一个用于显示消息的诊断属性。

消息没有具体的 [value]（因此 [value] 将返回 null），消息本身会作为描述存储。
