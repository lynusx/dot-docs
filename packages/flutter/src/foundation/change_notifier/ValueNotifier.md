---
title: ValueNotifier
slug: ValueNotifier-class
---

一个持有单个值的 [ChangeNotifier]。

当 [value] 被替换为一个新值，且该新值根据相等运算符（`==`）判断与旧值**不相等**时，此类会通知其监听器。

## 限制

通知的触发依据是**相等性（`==`）**，而不是值本身内部的变化（mutation）。因此，对可变对象所做的、不影响其相等性的更改，不会导致监听器收到通知。

例如，`ValueNotifier<List<int>>` 在原地修改现有列表内容时不会通知监听器；只有当一个新值被赋给 `value` 属性时（即 `value = newValue`），它才会通知监听器，而相等性由 `==` 判定。

由于这种行为，[ValueNotifier] 最适合配合不可变的数据类型使用。

对于可变数据类型，可以考虑直接继承 [ChangeNotifier]，并在发生变化时手动调用 [notifyListeners]。

## 构造函数

### new

```dart
ValueNotifier(T _value)
```

创建一个包装此值的 [ChangeNotifier]。

## 实例属性

### value

override
无设置器
存储在此通知器（notifier）中的当前值。

当该值被替换为一个根据相等运算符 == 判断与旧值不相等的新值时，此类会通知其监听器。
