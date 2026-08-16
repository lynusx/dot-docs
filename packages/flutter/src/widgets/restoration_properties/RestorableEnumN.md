---
title: RestorableEnumN
slug: RestorableEnumN-class
---

一个知道如何存储和恢复可空 [Enum] 类型的 [RestorableProperty]。

{@macro flutter.widgets.RestorableNum}

这些值使用枚举的名称进行序列化，该名称通过 [EnumName.name] 扩展访问器获得。

所表示的值可以通过 [value] 获取器访问。枚举中的一组值可以通过 [values] 获取器访问。由于 [RestorableEnumN] 允许空值，这个集合会包含 null。

另请参阅：

- [RestorableEnum]，与此类相似，但知道如何存储和恢复非空的 [Enum] 类型。

## 构造函数

### new

```dart
RestorableEnumN(T? defaultValue, {required Iterable<T> values})
```

创建一个 [RestorableEnumN]。

{@macro flutter.widgets.RestorableNum.constructor}

## 实例属性

### values

此 [RestorableEnumN] 可能表示的一组非空值。

这是一个必填字段，用于提供可被序列化和恢复的枚举值。

如果在恢复时遇到一个既非 null 也不在此集合中的值，[fromPrimitives] 会触发断言。

它通常被设置为该枚举类型的 `values` 列表。

除了这个集合之外，由于 [RestorableEnumN] 允许可空值，null 同样是一个合法的值，即便它并未出现在这个集合中。

{@tool snippet} 例如，要创建一个值类型为 [AxisDirection] 枚举、默认值为 null 的 [RestorableEnumN]，可以按下面的代码构建：

```dart
RestorableEnumN<AxisDirection> axis = RestorableEnumN<AxisDirection>(null, values: AxisDirection.values);
```

{@end-tool}
