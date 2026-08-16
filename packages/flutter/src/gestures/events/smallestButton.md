---
title: smallestButton
slug: smallestButton-function
---

```dart
int smallestButton(int buttons)
```

返回 `buttons` 中整数值最小的按钮。

`buttons` 参数是一个位字段，其中每个被置位的比特都代表一个按钮。此函数返回最接近最低有效位的那个被置位的比特。

当 `buttons` 为零时，返回零。

示例：

```dart
assert(smallestButton(0x01) == 0x01);
assert(smallestButton(0x11) == 0x01);
assert(smallestButton(0x10) == 0x10);
assert(smallestButton(0) == 0);
```

另请参阅：

- [isSingleButton]，检查 `buttons` 是否恰好只包含一个按钮。
