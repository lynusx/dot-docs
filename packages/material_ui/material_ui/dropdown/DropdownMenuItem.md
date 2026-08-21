---
title: DropdownMenuItem
slug: DropdownMenuItem-class
---

由 [DropdownButton] 创建的菜单中的一个条目。

类型 `T` 是该条目所代表的值的类型。给定菜单中的所有条目所代表的值类型必须一致。

## 构造函数

### new

```dart
const DropdownMenuItem({
  super.key,
  VoidCallback? onTap,
  T? value,
  bool enabled = true,
  AlignmentGeometry alignment,
  required Widget child,
})
```

为下拉菜单创建一个条目。

[child] 参数是必需的。

## 实例属性

### enabled

用户是否可以选择此菜单项。

默认为 `true`。

### onTap

点按此下拉菜单项时调用。

### value

用户选择此菜单项时要返回的值。

最终会在调用 [DropdownButton.onChanged] 时返回。
