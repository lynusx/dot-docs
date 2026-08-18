---
title: Enum
slug: Enum-class
---

枚举值。

所有使用 `enum` 声明引入的类型和值都实现此类。非平台类不能扩展或混入此类，具体类也不能实现该接口。

用于命名 `enum` 值的标识符可通过该 `enum` 值上的 [EnumName.name] 扩展属性以 [String] 形式获取。

## 静态方法

### compareByIndex

```dart
int compareByIndex(T value1, T value2)
```

按 [index] 比较两个枚举值。

这是一个用于枚举类型的通用 [Comparator] 函数，按枚举值的 [index] 排序，该值对应 `enum` 声明中枚举元素的源码声明顺序。

示例：

```dart
enum Season { spring, summer, autumn, winter }

void main() {
  var relationByIndex =
      Enum.compareByIndex(Season.spring, Season.summer); // < 0
  relationByIndex =
      Enum.compareByIndex(Season.summer, Season.spring); // > 0
  relationByIndex =
      Enum.compareByIndex(Season.spring, Season.winter); // < 0
  relationByIndex =
      Enum.compareByIndex(Season.winter, Season.spring); // > 0
}
```

### compareByName

```dart
int compareByName(T value1, T value2)
```

按名称比较枚举值。

枚举值的 [EnumName.name] 是一个字符串，表示声明该枚举值时使用的源码名称。

此 [Comparator] 通过比较名称来比较两个枚举值，可用于按名称对枚举值排序。比较使用 [String.compareTo]，因此区分大小写。

示例：

```dart
enum Season { spring, summer, autumn, winter }

void main() {
  var seasons = [...Season.values]..sort(Enum.compareByName);
  print(seasons);
  // [Season.autumn, Season.spring, Season.summer, Season.winter]
}
```

## 实例属性

### index

no setter
枚举值的数字标识符。

单个枚举中的值从 0 开始连续编号，直到值的数量减一为止。这个值同时也是该枚举类型静态 `values` 列表中对应值的索引。
