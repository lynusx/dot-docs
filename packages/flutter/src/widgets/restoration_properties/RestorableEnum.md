---
title: RestorableEnum
slug: RestorableEnum-class
---

一个知道如何存储和恢复 [Enum] 类型的 [RestorableProperty]。

{@macro flutter.widgets.RestorableNum}

这些值使用枚举的名称进行序列化，该名称通过 [EnumName.name] 扩展访问器获得。

所表示的值可以通过 [value] 获取器访问。

另请参阅：

- [RestorableEnumN]，与此类相似，但知道如何存储和恢复可空的 [Enum] 类型。

## 构造函数

### new

```dart
RestorableEnum(T defaultValue, {required Iterable<T> values})
```

创建一个 [RestorableEnum]。

{@macro flutter.widgets.RestorableNum.constructor}

## 实例属性

### values

此 [RestorableEnum] 可能表示的一组值。

这是一个必填字段，用于提供可被序列化和恢复的枚举值。

如果在恢复时遇到一个不在此集合中的值，[fromPrimitives] 会触发断言。

它通常被设置为该枚举类型的 `values` 列表。

{@tool snippet} 例如，要创建一个值类型为 [AxisDirection] 枚举、默认值为 [AxisDirection.up] 的 [RestorableEnum]，可以按下面的代码构建：

```dart
RestorableEnum<AxisDirection> axis = RestorableEnum<AxisDirection>(AxisDirection.up, values: AxisDirection.values);
```

{@end-tool}
