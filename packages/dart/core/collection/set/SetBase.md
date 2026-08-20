---
title: SetBase
slug: SetBase-class
---

[Set] 的基础实现。

此类提供了 `Set` 的基础实现，只依赖以下抽象成员：[add]、[contains]、[lookup]、[remove]、[iterator]、[length] 和 [toSet]。

其中一些方法假定 `toSet` 会创建一个可修改的集合。如果将此基类用于一个不可修改的集合（此时 `toSet` 应返回一个不可修改的集合），则需要重新实现 [retainAll]、[union]、[intersection] 和 [difference]。

使用此基类的 `Set` 实现应考虑同时以常数时间实现 `clear`。默认实现的方式是逐个移除所有元素。

## 静态方法

### setToString

```dart
String setToString(Set set)
```

将 [Set] 转换为 [String]。

通过将每个元素转换为字符串（调用 [Object.toString]），并用 ", " 连接这些字符串，再将结果包裹在 "{" 和 "}" 中，把 [set] 转换为字符串。

能处理循环引用的情况，即其中一个元素转换为字符串时又会再次触发 [set] 转换为字符串。
