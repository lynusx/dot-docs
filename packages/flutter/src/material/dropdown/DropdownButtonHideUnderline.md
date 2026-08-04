---
title: DropdownButtonHideUnderline
slug: DropdownButtonHideUnderline-class
---

An inherited widget that causes any descendant [DropdownButton] widgets to not include their regular underline.

This is used by [DataTable] to remove the underline from any [DropdownButton] widgets placed within material data tables, as required by the Material Design specification.

## 构造函数

### new

```dart
const DropdownButtonHideUnderline({Key? key, required Widget child})
```

Creates a [DropdownButtonHideUnderline]. A non-null [child] must be given.

## 静态方法

### at

```dart
bool at(BuildContext context)
```

Returns whether the underline of [DropdownButton] widgets should be hidden.

