---
title: EnumByName
slug: EnumByName-extension
---

按名称访问枚举值。

这是对一组枚举值的扩展，用于枚举类型的 `values` 列表，允许按名称查找值。

由于枚举类通常规模较小，[byName] 的查找通过线性遍历所有值并比较其名称与给定名称来完成。如果需要更高效的查找（比如查找操作非常频繁），可以考虑改用 [asNameMap] 构建一个映射：

```dart
static myEnumNameMap = MyEnum.values.asNameMap();
```

然后使用该映射进行查找。

## 实例方法

### asNameMap

```dart
Map<String, T> asNameMap()
```

创建一个从枚举值名称到值本身的映射。

调用此方法的集合应包含名称互不相同的枚举，就像枚举类的 `values` 列表那样。生成的映射中每个名称最多只能对应一个值，因此如果有两个或更多枚举值同名（无论是同一个值，还是不同枚举类型的值），返回的映射中最多只会保留其中一个。

### byName

```dart
T byName(String name)
```

在此列表中查找名称为 [name] 的枚举值。

遍历此集合，查找名称（由 [EnumName.name] 报告）为 [name] 的枚举。返回第一个匹配该名称的值。必须能找到这样一个值。
