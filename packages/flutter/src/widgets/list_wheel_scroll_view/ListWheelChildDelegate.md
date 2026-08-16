---
title: ListWheelChildDelegate
slug: ListWheelChildDelegate-class
---

一个为 [ListWheelScrollView] 提供子项的委托。

[ListWheelScrollView] 会在布局期间惰性构造其子项，以避免创建超出 [Viewport] 可见范围的子项。该委托负责在这一阶段为 [ListWheelScrollView] 提供子项。

另请参阅：

- [ListWheelChildListDelegate]，一个使用显式列表提供子项的委托。
- [ListWheelChildLoopingListDelegate]，一个通过循环显式列表来提供无限子项的委托。
- [ListWheelChildBuilderDelegate]，一个使用构建器回调提供子项的委托。

## 实例属性

### estimatedChildCount

无 setter
返回该委托将构建的子项数量的估计值。

## 实例方法

### build

```dart
Widget? build(BuildContext context, int index)
```

返回给定索引处的子项。如果该索引处的子项不存在，则返回 null。

### shouldRebuild

```dart
bool shouldRebuild(covariant ListWheelChildDelegate oldDelegate)
```

调用以检查该委托与旧委托是否确实存在“差异”，以便调用方决定是否需要重建。

### trueIndexOf

```dart
int trueIndexOf(int index)
```

返回在给定索引处构建的子项对应的真实索引。默认情况下与给定索引相同，但如果该委托是 [ListWheelChildLoopingListDelegate]，该值就是委托循环所指向的真实元素的索引。

示例：[ListWheelChildLoopingListDelegate] 是通过循环一个长度为 8 的列表构建的。此时，trueIndexOf(10) = 2，trueIndexOf(-5) = 3。
