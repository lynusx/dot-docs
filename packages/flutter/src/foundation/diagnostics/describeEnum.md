---
title: describeEnum
slug: describeEnum-function
---

```dart
String describeEnum(Object enumEntry)
```

返回某个枚举值的简短描述。

从 `enumEntry.toString()` 中去掉枚举类名。

对于真正的枚举类型，这与直接在枚举值上调用 `name` 获取器（参见 [EnumName.name]，Dart 2.15 引入的特性）是等效的，因此显得多余。

此函数也可用于 `toString` 返回值形式与枚举相同（类名、一个点、再加上取值名称）的类。例如，它被用于 [SemanticsAction]——该类的写法看起来像枚举，但实际上是一个定制类，目的是让索引值能被设置为 2 的幂，而不是连续的整数。

{@tool snippet}

```dart
enum Day {
  monday, tuesday, wednesday, thursday, friday, saturday, sunday
}

void validateDescribeEnum() {
  assert(Day.monday.toString() == 'Day.monday');
  // ignore: deprecated_member_use
  assert(describeEnum(Day.monday) == 'monday');
  assert(Day.monday.name == 'monday'); // preferred for real enums
}
```

{@end-tool}
