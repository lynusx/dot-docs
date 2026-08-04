---
title: describeEnum
slug: describeEnum-function
---

```dart
String describeEnum(Object enumEntry)
```

Returns a short description of an enum value.

Strips off the enum class name from the `enumEntry.toString()`.

For real enums, this is redundant with calling the `name` getter on the enum value (see [EnumName.name]), a feature that was added to Dart 2.15.

This function can also be used with classes whose `toString` return a value in the same form as an enum (the class name, a dot, then the value name). For example, it's used with [SemanticsAction], which is written to appear to be an enum but is actually a bespoke class so that the index values can be set as powers of two instead of as sequential integers.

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

