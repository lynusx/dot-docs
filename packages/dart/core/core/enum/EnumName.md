---
title: EnumName
slug: EnumName-extension
---

访问枚举值的名称。

此方法被声明为扩展方法而非实例方法，是为了允许枚举值拥有名为 `name` 的值。

## 实例属性

### name

no setter
枚举值的名称。

该名称是一个字符串，包含声明该枚举值时使用的源码标识符。

例如，给定如下声明：

```dart
enum MyEnum {
  value1,
  value2
}
```

`MyEnum.value1.name` 的结果是字符串 `"value1"`。
