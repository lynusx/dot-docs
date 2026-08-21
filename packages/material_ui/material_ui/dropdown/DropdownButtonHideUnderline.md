---
title: DropdownButtonHideUnderline
slug: DropdownButtonHideUnderline-class
---

一个 InheritedWidget，会使其所有后代 [DropdownButton] 组件不再包含它们通常带有的下划线。

按照 Material Design 规范的要求，[DataTable] 使用此组件移除放置在 Material 数据表格中的所有 [DropdownButton] 组件的下划线。

## 构造函数

### new

```dart
const DropdownButtonHideUnderline({super.key, required super.child})
```

创建一个 [DropdownButtonHideUnderline]。必须提供一个非空的 [child]。

## 静态方法

### at

```dart
bool at(BuildContext context)
```

返回 [DropdownButton] 组件的下划线是否应该被隐藏。
