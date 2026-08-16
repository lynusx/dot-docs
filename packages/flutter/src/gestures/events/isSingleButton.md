---
title: isSingleButton
slug: isSingleButton-function
---

```dart
bool isSingleButton(int buttons)
```

返回 `buttons` 是否只包含一个按钮。

`buttons` 参数是一个位字段，其中每个被置位的比特都代表一个按钮。此函数返回给定整数中是否只有一个比特被置位。

当 `buttons` 为零时，返回 false。

示例：

```dart
  assert(isSingleButton(0x1));
  assert(!isSingleButton(0x11));
  assert(!isSingleButton(0));
```

另请参阅：

- [smallestButton]，返回 `buttons` 位字段中整数值最小的按钮。
