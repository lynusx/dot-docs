---
title: PopupMenuEntry
slug: PopupMenuEntry-class
---

Material Design 弹出菜单中条目的基类。

弹出菜单组件使用此接口与菜单项进行交互。要显示弹出菜单，请使用 [showMenu] 函数。要创建一个可以显示弹出菜单的按钮，可以考虑使用 [PopupMenuButton]。

类型 `T` 是此条目所表示值的类型。给定菜单中的所有条目所表示的值的类型必须一致。

一个 [PopupMenuEntry] 可以表示多个值（例如一行包含多个图标），也可以表示单个条目（例如带图标的菜单项，参见 [PopupMenuItem]），或者不表示任何值（例如 [PopupMenuDivider]）。

另请参阅：

- [PopupMenuItem]，表示单个值的弹出菜单条目。
- [PopupMenuDivider]，仅为一条水平线的弹出菜单条目。
- [CheckedPopupMenuItem]，带对勾标记的弹出菜单项。
- [showMenu]，在给定位置动态显示弹出菜单的方法。
- [PopupMenuButton]，点击后会自动显示菜单的 [IconButton]。

## 构造函数

### new

```dart
const PopupMenuEntry({super.key})
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，以便在 const 表达式中使用。

## 实例属性

### height

no setter
此条目所占用的垂直空间量。

如果提供了 `initialValue` 参数，调用 [showMenu] 方法时会使用此值，以便在将所选条目与给定的 `position` 对齐时确定此条目的位置。否则会忽略此值。

## 实例方法

### represents

```dart
bool represents(T? value)
```

此条目是否表示某个特定的值。

调用 [showMenu] 时，会使用此方法将表示 `initialValue`（如果有）的条目与给定的 `position` 对齐；随后还会针对每个条目调用此方法，以确定是否应高亮显示该条目（如果方法返回 true，该条目的背景颜色将被设置为环境中的 [ThemeData.highlightColor]）。如果 `initialValue` 为 null，则不会调用此方法。

如果此 [PopupMenuEntry] 表示单个值，当参数与该值匹配时应返回 true。如果表示多个值，当参数与其中任意一个值匹配时应返回 true。
